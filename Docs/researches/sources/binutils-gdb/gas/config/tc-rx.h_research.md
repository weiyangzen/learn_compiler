# Research: sources/binutils-gdb/gas/config/tc-rx.h

Source group: `group-000196-0cf0767d0c6d`
Grouped report: `Docs/researches/groups/group-000196-0cf0767d0c6d_research.md`

## `sources/binutils-gdb/gas/config/tc-rx.h`
Purpose: GAS target configuration header for RX, connecting `tc-rx.c` into generic assembler infrastructure.

Important symbols/configuration:
- Declares target identity and formats:
  - `TC_RX`
  - `TARGET_ARCH bfd_arch_rx`
  - `TARGET_FORMAT` varies by Linux/non-Linux and data endianness.
- Hooks target behavior:
  - `md_relax_frag(SEG, FRAGP, STRETCH) rx_relax_frag(..., max_iterations)`
  - `TC_FRAG_INIT rx_frag_init`
  - `TC_CONS_FIX_NEW rx_cons_fix_new`
  - `HANDLE_ALIGN rx_handle_align`
  - `elf_tc_final_processing rx_elf_final_processing`
  - `md_start_line_hook rx_start_line`
- Enables special code alignment via `md_do_align`, using `frag_align_code` when fill is absent or default NOP.
- Renesas-vs-conventional section names are abstracted by `TEXT_SECTION_NAME`, `DATA_SECTION_NAME`, `BSS_SECTION_NAME`.

Dependencies:
- Requires `rx_relax_frag`’s extra `max_iterations` parameter; comment notes this reaches into `write.c`’s local relaxation budget to avoid PR 24464-style infinite iteration.

Integration role:
- Defines assembler-level policies around local labels, diff expressions, relocation forcing, alignment/NOP filling, and section naming, all of which shape the behavior of generic GAS passes.

Risks:
- The `md_relax_frag` macro depends on a nonstandard caller-local symbol `max_iterations`; it is tightly coupled to GAS internals.
- `TARGET_BYTES_BIG_ENDIAN 0` despite selectable data endianness is intentional but easy to misread when debugging emitted bytes.

Study notes:
- This header is the map for why RX behavior differs from “normal” GAS, especially alignment handling and start-of-line preprocessing.
