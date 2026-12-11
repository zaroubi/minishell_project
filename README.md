# Minishell

A simplified Unix shell implemented in C as a 42 project.

## Features

- Command parsing and tokenization
- Environment variable expansion
- Single and double quote handling
- Pipes and input/output redirections
- External command execution
- Signal handling
- Garbage collection for project-owned allocations
- Built-in commands: `cd`, `echo`, `pwd`, `export`, `unset`, `env`, and `exit`

## Build

Requirements: `cc`, `make`, and GNU Readline development files.

```bash
cd mini
make
```

This creates the `minishell` executable.

## Run

```bash
cd mini
./minishell
```

The shell supports typical commands and pipelines, for example:

```text
echo "hello" | cat
export NAME=42
echo $NAME
cat < input.txt > output.txt
```
