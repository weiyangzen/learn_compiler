# Research: sources/binutils-gdb/gdb/arm-netbsd-tdep.c

Source group: `group-000282-a4e713f0b7c3`
Grouped report: `Docs/researches/groups/group-000282-a4e713f0b7c3_research.md`

## `sources/binutils-gdb/gdb/arm-netbsd-tdep.c`
Purpose: target-dependent NetBSD/ARM ABI layer for `gdbarch`, defining breakpoint encodings, core-file register-section decoding, longjmp metadata, and ELF/OSABI initialization.

Important symbols/configuration:
- `ARM_NBSD_JB_PC` and `ARM_NBSD_JB_ELEMENT_SIZE` describe the longjmp buffer layout.
- Breakpoint opcode tables override ARM/Thumb breakpoint bytes for little- and big-endian NetBSD.
- `struct arm_nbsd_reg` mirrors NetBSD kernel `struct reg`.
- `arm_nbsd_supply_gregset(...)` maps kernel register images into GDB register cache, including PC masking and APCS-26/APCS-32 PSR handling.
- `arm_nbsd_iterate_over_regset_sections(...)` exposes only a `.reg` core section.
- `arm_netbsd_init_abi_common(...)` and `arm_netbsd_elf_init_abi(...)` install regset iteration, software single-step, NetBSD ABI defaults, and SVR4 shared-library ops.

Dependencies:
- ARM architecture support from `arch/arm.h` and `arm-tdep.h`.
- NetBSD and ELF glue from `netbsd-tdep.h`, `osabi.h`, and `solib-svr4.h`.
- `regset.h` for core-note decoding callbacks.

Integration role:
- Shared ABI/configuration layer used by the native backend and by core-file consumers.
- Supplies the `arm_nbsd_supply_gregset` entry point declared in the companion header and consumed by `arm-netbsd-nat.c`.

Risks:
- Floating-point core-note support is explicitly absent; comments note NetBSD 9.1 RC1 did not emit FP notes, so future kernel changes would require both new regset parsing and a core-description selector.
- `struct arm_nbsd_reg` must stay aligned with NetBSD kernel headers; drift would silently corrupt register decoding.
- The default-case `internal_error` on byte order is appropriate but fatal.

Study notes:
- NetBSD/ARM defaults `fp_model` from `ARM_FLOAT_AUTO` to `ARM_FLOAT_SOFT_VFP`, which affects register/ABI expectations even before runtime probing.
- The code separates “common ABI” from ELF-specific init; this is the extension point if additional NetBSD ARM binary formats appear.
