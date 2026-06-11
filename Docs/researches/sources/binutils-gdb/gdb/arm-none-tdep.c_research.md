# Research: sources/binutils-gdb/gdb/arm-none-tdep.c

Source group: `group-000282-a4e713f0b7c3`
Grouped report: `Docs/researches/groups/group-000282-a4e713f0b7c3_research.md`

## `sources/binutils-gdb/gdb/arm-none-tdep.c`
Purpose: bare-metal / OSABI-`NONE` ARM target support for core-file register notes, especially GNU/Linux-style general-register layout and an optional VFP note.

Important symbols/configuration:
- `ARM_NONE_SIZEOF_GREGSET`, `ARM_NONE_SIZEOF_VFP`, and `ARM_NONE_CPSR_GREGNUM` define note sizes/layout.
- `arm_none_supply_gregset` / `arm_none_collect_gregset` translate `.reg` note contents to and from `regcache`.
- `arm_none_supply_vfp` / `arm_none_collect_vfp` do the same for `.reg-arm-vfp`.
- `arm_none_gregset` and `arm_none_vfpregset` are `regset` descriptors.
- `arm_none_iterate_over_regset_sections` conditionally advertises the VFP note based on `tdep->vfp_register_count`.
- `arm_none_init_abi` optionally calls `elf_none_init_abi` and installs the regset iterator.

Dependencies:
- ARM register numbering and ABI state from `arm-tdep.h`.
- Integer packing helpers from `extract-store-integer.h`.
- Core-note machinery from `regset.h`.
- Optional ELF “none” ABI setup through `elf-none-tdep.h` when `HAVE_ELF` is enabled.

Integration role:
- Lets GDB read and write bare-metal ARM core files without OS-specific process support.
- Uses a Linux-like register note layout as the de facto wire format for “none”.

Risks:
- Layout assumptions are hard-coded; if a producer uses a different bare-metal/core-note convention, decoding will be wrong with no negotiation.
- `len` is accepted but never validated in supply/collect helpers.
- VFP handling assumes a full 32-register D0-D31 block plus FPSCR, not smaller VFP variants.

Study notes:
- PC supply strips architecture-specific mode/address bits before caching; collection writes raw `PC` back.
- APCS-26 compatibility is still preserved by aliasing PSR onto the PC slot when `arm_apcs_32` is false.
