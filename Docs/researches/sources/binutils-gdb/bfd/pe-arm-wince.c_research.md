# Research: sources/binutils-gdb/bfd/pe-arm-wince.c

Source group: `group-000144-5f1c5d9f206f`
Grouped report: `Docs/researches/groups/group-000144-5f1c5d9f206f_research.md`

## `sources/binutils-gdb/bfd/pe-arm-wince.c`
Purpose: WinCE-specific wrapper around the generic ARM PE backend.

Important symbols/configuration: overrides target names/vectors (`arm_pe_wince_*`), removes leading underscores (`TARGET_UNDERSCORE 0`, `USER_LABEL_PREFIX ""`), sets local label prefix `.`, replaces `bfd_pe_print_pdata` with `_bfd_pe_print_ce_compressed_pdata`, and redirects ARM interworking hooks to WinCE-specific implementations (`bfd_arm_wince_pe_*`).

Dependencies: depends on `pe-arm.c`, which in turn specializes `coff-arm.c`. The WinCE-specific pdata printer and interworking helpers must exist elsewhere in the BFD PE/ARM codebase.

Integration role: selects WinCE ABI quirks without duplicating the main ARM PE implementation. This is effectively a configuration veneer.

Risks: behavior is opaque unless the downstream WinCE hook implementations are inspected. Symbol decoration differences and compressed pdata handling are ABI-visible, so wrong hook wiring here would affect unwind/debug/runtime compatibility.

Study notes: compare against `pe-arm.c` to isolate exactly what WinCE changes: naming, pdata decoding, and interworking/allocation flow.
