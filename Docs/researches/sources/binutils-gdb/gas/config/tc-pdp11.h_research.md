# Research: sources/binutils-gdb/gas/config/tc-pdp11.h

Source group: `group-000193-564b60ec9b9a`
Grouped report: `Docs/researches/groups/group-000193-564b60ec9b9a_research.md`

## `sources/binutils-gdb/gas/config/tc-pdp11.h`
Purpose: minimal PDP-11 target header defining target identity and one lexer tweak.

Important symbols/configuration:
- `TC_PDP11`, `TARGET_FORMAT "a.out-pdp11"`, `TARGET_ARCH bfd_arch_pdp11`, `TARGET_BYTES_BIG_ENDIAN 0`.
- `LEX_TILDE (LEX_BEGIN_NAME | LEX_NAME)`: allows `~` in names/tokens per GAS lexer flags.
- `md_operand(x)` is empty; operand preprocessing is done in the `.c` parser.
- Declares `md_chars_to_number`.

Dependencies:
- Relies on generic GAS target-header hooks; the implementation lives almost entirely in `tc-pdp11.c`.

Integration role:
- Selects a.out PDP-11 output and low-level lexer/endianness behavior used by generic GAS code.

Risks:
- Very little policy here; most risk is from the hardcoded output format if toolchain expectations differ.

Study notes:
- This header is intentionally thin; the interesting target behavior is almost all in the `.c` file.
