

# C0 Compiler

## Description
A complete compiler implementation for a subset of the C programming language (C0). The project implements the full compilation pipeline including lexical analysis, recursive descent parsing, semantic analysis, Abstract Syntax Tree (AST) construction, Three-Address Code (TAC) generation, and final MIPS assembly code output. It also includes comprehensive testing resources and Python utilities for AST/TAC generation and grammar verification.

## Features
- 🔍 **Lexical Analysis**: DFA-based tokenizer supporting C keywords, operators, literals, and identifiers.
- 🌳 **Parsing & AST**: Recursive descent parser generating structured ASTs with JSON serialization support.
- 📝 **Intermediate Representation**: Robust TAC generation with support for labels, variables, control flow, and function calls.
- ⚙️ **Optimization**: Planned support for Local Value Numbering (LVN) and Super-Local Value Numbering (SVN).
- 💻 **Code Generation**: Register allocation, stack frame management, and direct MIPS assembly output.
- 🧪 **Testing & Utilities**: Python scripts for AST/TAC generation, tokenization, and grammar validation.

## Architecture
- `compiler/src/` & `compiler/include/`: Core C++ implementation of the compiler pipeline (Lexer, Parser, AST, TAC, Generator).
- `compiler_test/`: Test suites, grammar resources, and Python utilities for generating and verifying ASTs/TACs.
- `design/`: Engineering documentation covering scanning, parsing, grammar specifications, and code generation strategies.
- `compiler/thirdparty/`: External dependencies (`argparse.hpp` for CLI parsing, `json.hpp` for serialization).

## Installation
The project is written in C++. To build it locally:
1. Ensure you have a C++ compiler supporting C++11 or later (e.g., `g++` or `clang++`).
2. Ensure the third-party headers (`argparse.hpp`, `json.hpp`) are accessible in your include path.
3. Compile the project. A typical manual build command:
   ```bash
   g++ -std=c++11 -O2 -I compiler/include -I compiler/thirdparty -o c0compiler compiler/src/*.cpp
   ```
   *(If a `Makefile` or `CMakeLists.txt` is provided in the repository root, use that instead.)*

## Usage
The compiled executable accepts a C0 source file and outputs MIPS assembly.

**Syntax:**
```bash
./c0compiler [input_file] [options]
```

**Arguments:**
| Argument | Description |
|----------|-------------|
| `<input_file>` | Path to the C0 source code file. |
| `-o, --output <filename>` | Specify the output assembly file. Defaults to `a.asm`. |
| `--debug` | Enable debug mode for intermediate output and diagnostics. |

**Example:**
```bash
./c0compiler main.c -o output.asm --debug
```

## Testing & Development
The repository includes Python-based utilities to assist with testing and intermediate code generation:
- `compiler_test/resources/parse/txt2token.py`: Converts plain text source snippets into token streams for parser testing.
- `compiler_test/resources/generator/py/`: Python scripts that construct AST/TAC nodes and print them as JSON (e.g., `test.py`, `aplusb.py`).
- `design/grammar/`: Grammar definitions in Chinese (`grammar.zh`) and English (`grammar.en`) with validation scripts.

Run Python utilities with Python 3:
```bash
python3 compiler_test/resources/generator/py/test.py
```

## License
This project is open-source. See individual source files for specific license or copyright notices.
