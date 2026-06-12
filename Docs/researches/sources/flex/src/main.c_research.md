# Research: sources/flex/src/main.c

## Purpose
This file is the top-level driver for the `flex` executable. It owns process startup and shutdown, global compiler state initialization, option validation, input loading, skeleton emission, DFA table generation, and final output assembly for generated scanners.

## Important APIs/Data Structures
- Entry points:
  - `flex_main(int argc, char *argv[])`
  - `main(int argc, char *argv[])`
  - `flexinit(int argc, char **argv)`
  - `readin(void)`
  - `flexend(int exit_status)`
  - `check_options(void)`
- Global control/state bundles:
  - `struct ctrl_bundle_t ctrl`
  - `struct env_bundle_t env`
  - `struct yytbl_writer tableswr`
- Major global arrays and counters:
  - NFA/DFA storage such as `firstst`, `lastst`, `transchar`, `nxt`, `chk`, `base`, `def`
  - rule/start-condition state such as `num_rules`, `rule_linenum`, `lastsc`, `scset`, `scbol`, `sceof`
  - output buffers such as `action_array`, `defs1_offset`, `prolog_offset`, `action_offset`
- Process control:
  - `jmp_buf flex_main_jmp_buf` for non-local exit handling
  - `tablesext`, `tablesverify`, `gentables` for external table emission mode

## Control Flow
1. `main()` delegates into `flex_main()`.
2. `flex_main()` installs a `setjmp` recovery point, then calls `flexinit()` to parse arguments, choose backend/skeleton behavior, allocate core buffers, and open input/output streams.
3. `readin()` triggers parsing of the scanner specification through the generated parser and lexer pipeline.
4. After parsing, `skelout()` is called repeatedly to stream skeleton sections while `make_tables()` and the buffered user actions/prolog sections are interleaved into the output.
5. The file emits generated constants, DFA tables, EOF arms, remaining section 3 text, and optional table serialization content.
6. `flexend()` and the `setjmp` exit path flush files, wait for children, and normalize exit codes.

## Dependencies
- Internal headers:
  - `flexdef.h`
  - `version.h`
  - `options.h`
  - `tables.h`
  - `parse.h`
- Consumes parser/lexer products from `parse.y`, `scan.l`, and `yylex.c`.
- Calls into code-generation and automata subsystems declared through `flexdef.h`, including skeleton output, table builders, DFA/NFA helpers, diagnostics, and allocation utilities.

## Integration Points
- Central integration hub for nearly every source file in this subset:
  - option enumeration from `options.c` and `options.h`
  - table serialization from `tables.c` and `tables_shared.c`
  - skeleton selection from `skeletons.c`
  - parser actions and tokenization from `parse.y`, `scan.l`, and `yylex.c`
- Reads `FLEX_VERSION` from `version.h` and uses it in generated output and table headers.
- Writes either normal generated scanner code, external table files, or both depending on runtime flags.

## Risks
- Heavy reliance on mutable globals makes sequencing critical and complicates reuse or reentrancy.
- `setjmp`/`longjmp` based termination can bypass local cleanup assumptions in lower layers.
- Many option interactions are validated here; drift from `options.c` or `%option` handling in `scan.l` can cause silent inconsistencies.
- Output generation interleaves skeleton fragments, buffered user code, and generated tables; offset corruption in `action_array` would be hard to diagnose.

## Test/Build Signals
- This file is on the main build path for the `flex` binary and is exercised by essentially every end-to-end scanner generation test.
- The presence of `tablesverify`, verbose statistics, warning emission, and trace modes indicates frequent use in regression and compatibility testing.
- `sources/flex/tests/Makefile.am` signals broad coverage for features controlled here: reentrant scanners, C++ modes, headers, tables, prefixes, top blocks, and multiple scanners.
