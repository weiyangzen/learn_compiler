# Research: sources/gcc/libgcc/config/avr/libf7/f7renames.sh

## Purpose
This shell generator emits `f7-renames.h`, the macro rename layer for LIBF7 symbols. It lets the build choose a prefix once and then derive rename blocks for C functions, constants, and assembly helpers from lists passed on the command line.

## Important APIs/Data Structures
- Positional inputs:
  - `$1` after shifting `what`: prefix `PRE`.
  - Remaining arguments: symbol lists or metadata depending on mode.
- Modes: `head`, `c`, `cst`, `asm`, `tail`.
- Output forms:
  - `#define F7_(name) ${PRE}##name`
  - `#define f7_<name> ${PRE}<name>`
  - `#define f7_const_<name> ${PRE}const_<name>`
  - `#define f7_<name>_asm ${PRE}<name>_asm`

## Control Flow
The script parses a mode in `what`, shifts off the chosen prefix, then dispatches via `case`. `head` prints the header prologue and prefix macros. `c`, `cst`, and `asm` iterate over remaining symbol names and emit the corresponding `#define` mappings, but only when the prefix is not the default raw `f7_`. `tail` closes the include guard. Any unknown mode exits with status 1.

## Dependencies
- Requires a POSIX shell and standard `cat`, `basename`, and `echo`.
- Consumes naming inventories supplied by the make system, specifically the `F7F`, `F7F_cst`, and `F7F_asm` lists mentioned in its generated output comments.
- Downstream dependency is `f7-renames.h`.

## Integration Points
- Works with `libf7-common.mk`, which defines the symbol lists and configured prefix.
- Its output is included by `libf7.h` and used by both C and assembly sources.
- The separation into `head`/body/`tail` modes makes it easy for make rules to concatenate multiple symbol classes into one header.

## Risks
- The script trusts positional arguments; a shifted or malformed invocation produces a syntactically valid but semantically wrong header.
- Default-prefix suppression means builds with `PRE=f7_` intentionally emit fewer renames; callers must understand that asymmetry.
- Because generated output names downstream consumers in comments, stale invocation metadata can mislead debugging even if the macros are functionally correct.

## Test/Build Signals
- Exit status 1 on unknown mode is the main explicit failure signal.
- The generated comment block embeds the chosen prefix and generator name, which helps confirm the build invocation.
- Distinct output modes show this script is intended to be assembled into a single header by higher-level build logic rather than run once monolithically.
