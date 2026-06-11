# Research: sources/binutils-gdb/bfd/netbsd.h

Source group: `group-000143-dabacf36dca3`
Grouped report: `Docs/researches/groups/group-000143-dabacf36dca3_research.md`

## `sources/binutils-gdb/bfd/netbsd.h`
Purpose: Shared NetBSD a.out backend definitions and the common object-writer implementation used by NetBSD-specific targets.

Important symbols/configuration:
- A.out bitfield helpers: `N_MACHTYPE`, `N_FLAGS`, `N_SET_INFO`, `N_SET_MACHTYPE`, `N_SET_FLAGS`.
- NetBSD conventions: `TEXT_START_ADDR`, `N_HEADER_IN_TEXT(x)`, `N_SHARED_LIB(x)`, `SWAP_MAGIC(ext)`, `MY_entry_is_text_address`, `MY_text_includes_header`.
- Writer hook: `MY(write_object_contents)`.

Dependencies:
- Pulls in generic a.out support through `libaout.h` and `aout-target.h`.
- Relies on target-provided macros such as `MY`, `NAME`, `DEFAULT_ARCH`, `DEFAULT_MID`, and `TARGET_IS_BIG_ENDIAN_P`.

Integration role:
- Acts as a template header included by concrete NetBSD target files like `ns32knetbsd.c`.
- `MY(write_object_contents)` finalizes `execp`, sets relocation entry size, chooses machine ID, fixes endianness of `a_info` for NetBSD’s always-big-endian magic word, and emits headers with `WRITE_HEADERS`.

Risks:
- Macro-driven design is powerful but brittle; correctness depends on includer-defined macros being coherent.
- The manual byte swap of `a_info` under `!TARGET_IS_BIG_ENDIAN_P` is easy to miss when porting.
- Only the machine-type branch is customized here; other arch-specific nuances must come from the includer/a.out framework.

Study notes:
- This file is more of a backend generator fragment than a standalone module.
- Understanding it requires reading it together with whichever target source defines `MY(...)` and related macros.
