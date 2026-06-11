## `sources/binutils-gdb/gdb/arm-netbsd-nat.c`
Purpose: native `gdb` target backend for debugging live NetBSD/ARM inferiors via `ptrace`, covering general registers, VFP/NEON state, and target-description selection.

Important symbols/configuration:
- `arm_netbsd_nat_target : nbsd_nat_target` overrides `fetch_registers`, `store_registers`, and `read_description`.
- `arm_supply_vfpregset`, `fetch_register`, `fetch_fp_register`, `fetch_fp_regs`, `store_register`, `store_regs`, `store_fp_register`, `store_fp_regs` implement register transfer logic.
- `read_description()` probes `machdep.fpu_present` and `machdep.neon_present` with `sysctlbyname` and selects `arm_read_description(...)` or `aarch32_read_description(false)`.
- Registration is through `INIT_GDB_FILE (arm_netbsd_nat)` and `add_inf_child_target`.

Dependencies:
- NetBSD kernel/user ABI headers: `<sys/ptrace.h>`, `<machine/reg.h>`, `<machine/frame.h>`.
- ARM target internals: `arm-tdep.h`, `arm-netbsd-tdep.h`, `aarch32-tdep.h`.
- GDB runtime objects: `regcache`, `gdbarch`, `target_desc`, `nbsd_nat_target`.

Integration role:
- This is the live-process half of NetBSD ARM support; it relies on `arm_nbsd_supply_gregset` from `arm-netbsd-tdep.c` to decode kernel `struct reg`.
- It bridges OS register layouts into GDB’s logical register numbers and decides whether the runtime register file includes VFP or NEON.

Risks:
- General-register dispatch uses `if (regno < ARM_F0_REGNUM || regno > ARM_FPS_REGNUM)` to distinguish FP registers; this assumes old ARM FP register-number ranges align with VFP handling, which is easy to get wrong if numbering changes.
- VFP loops use `<= tdep->vfp_register_count`; correctness depends on that field being a highest index rather than a count.
- `store_regs` writes a fully assembled `struct reg` without a preceding `PT_GETREGS`, so any kernel fields outside the populated members would be lost if the struct ever grows.
- Error messages are slightly inconsistent (`fetch_fp_regs` warns about “general registers”).

Study notes:
- The APCS-26/APCS-32 split is still handled explicitly for `PC`/`PS`; watch the `gdbarch_addr_bits_remove` masking logic.
- `lwp` is passed as the fourth `ptrace` argument, so per-thread register access is expected.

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

## `sources/binutils-gdb/gdb/arm-netbsd-tdep.h`
Purpose: minimal interface header exposing NetBSD/ARM general-register decoding to other GDB components.

Important symbols/configuration:
- Declares `arm_nbsd_supply_gregset(const struct regset *, struct regcache *, int, const void *, size_t);`.
- Protected by `GDB_ARM_NETBSD_TDEP_H`.

Dependencies:
- Uses forward-declared types from surrounding includes in consumers: `regset`, `regcache`, and `size_t`.

Integration role:
- Connects the NetBSD ABI layer in `arm-netbsd-tdep.c` with the native backend in `arm-netbsd-nat.c`.

Risks:
- Very thin header; consumers must include the right type definitions separately.
- Any signature drift between declaration and implementation would be caught only at compile time.

Study notes:
- This file intentionally exports only the gregset supplier, not wider ABI-init internals.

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

## `sources/binutils-gdb/gdb/arm-obsd-tdep.c`
Purpose: OpenBSD/ARM ABI support, mainly signal-trampoline unwinding, breakpoint customization, shared-library behavior, and core-regset hookup.

Important symbols/configuration:
- `armobsd_sigframe_init(...)` reconstructs register save locations from an OpenBSD signal frame, assuming `struct sigcontext` begins at `sp + 16`.
- `armobsd_sigframe` defines the trampoline instruction pattern and its unwinder callback.
- OpenBSD-specific Thumb breakpoint encodings are in `arm_obsd_thumb_{le,be}_breakpoint`.
- `armobsd_init_abi(...)` sets FP defaults, installs the trampoline unwinder, shared-library hooks, longjmp layout, regset iterator, structure-return convention, single-step handler, and endianness-specific Thumb breakpoints.

Dependencies:
- Frame-unwinding infrastructure: `trad-frame.h`, `tramp-frame.h`.
- OpenBSD shared code from `obsd-tdep.h`.
- ARM target support and SVR4 solib handling from `arm-tdep.h` and `solib-svr4.h`.

Integration role:
- This is the OpenBSD ARM `gdbarch` initializer; it teaches GDB how to unwind kernel-delivered signal trampolines and how to interact with OpenBSD userland ABI conventions.

Risks:
- Signal-frame offsets are hard-coded (`sp + 16`, PC at `+76`, GPRs starting `+12`); kernel ABI drift would break unwinding.
- It depends on external `armbsd_iterate_over_regset_sections`, which is not visible here; behavior of core-note handling cannot be assessed from this subset.
- The breakpoint override only touches Thumb; ARM breakpoint bytes come from broader ARM defaults.

Study notes:
- OpenBSD/ARM defaults to `pcc_struct_return`, unlike many modern ABIs.
- The trampoline pattern matches explicit `swi SYS_sigreturn` / `swi SYS_exit` sequences, so unwinding is signature-based rather than symbol-based.

## `sources/binutils-gdb/gdb/arm-pikeos-tdep.c`
Purpose: PikeOS-specific ARM OSABI detection and minimal ABI initialization.

Important symbols/configuration:
- `arm_pikeos_init_abi(...)` only installs `arm_software_single_step`.
- `arm_pikeos_osabi_sniffer(...)` scans the BFD symbol table for `_vm_stack` or `__p4_stack` and `_vm_stack_size` or `__p4_stack_end`; both pairs imply `GDB_OSABI_PIKEOS`.
- `INIT_GDB_FILE (arm_pikeos_tdep)` registers both the ELF-flavour sniffer and the PikeOS OSABI initializer.

Dependencies:
- BFD/object support from `objfiles.h`.
- ARM target support from `arm-tdep.h`.
- OSABI registration from `osabi.h`.

Integration role:
- Since PikeOS binaries are standard ELF, this file provides the only visible platform discrimination path in this subset.
- Once detected, it applies a very small ABI delta on top of generic ARM behavior.

Risks:
- Sniffing is heuristic and symbol-table dependent; stripped binaries or non-default linker scripts may not be detected.
- Detection requires both stack-related symbols, reducing false positives but increasing false negatives.
- ABI init is intentionally sparse; any PikeOS-specific calling convention, regset, solib, or signal handling is not represented here.

Study notes:
- The sniffer runs before minimal symtabs exist, so it uses raw BFD canonicalized symbols instead of GDB symbol abstractions.
- This file is a good example of OSABI identification decoupled from ELF target flavour.
