## `sources/bpf-next/arch/alpha/include/uapi/asm/ptrace.h`
- Purpose: defines the user-visible Alpha trap-frame ABI. `struct pt_regs` is the minimal syscall/exception save area; `struct switch_stack` is an extension used by signal/context-switch code.
- Dependencies/integration/risk/study notes: tightly coupled to low-level entry code and generated offsets (`ps` location is used as `SP_OFF` in assembly). ABI risk is high: field order, PAL-saved `trap_a*`, the alignment pad, and the `__KERNEL__`-gated FP array in `switch_stack` cannot change without breaking debuggers, signal frames, or ptrace consumers.

## `sources/bpf-next/arch/alpha/include/uapi/asm/reg.h`
- Purpose: assigns numeric offsets for Alpha exception-frame/core-register indexing (`EF_*`, `EF_SIZE`, `HWEF_SIZE`, `EF_SSIZE`). `CORE_REG()` maps a register number into a core-file/register-save buffer.
- Dependencies/integration/risk/study notes: this is effectively a serialized register ABI for core dumps and ptrace-style tooling. The `33*8` sizing bakes in 64-bit slots; any mismatch with actual save-frame layout or tooling expectations would be hard to diagnose.

## `sources/bpf-next/arch/alpha/include/uapi/asm/regdef.h`
- Purpose: assembler-friendly symbolic names for Alpha integer registers (`v0`, `a0`-`a5`, `s0`-`s6`, `ra`, `gp`, `sp`, `zero`).
- Dependencies/integration/risk/study notes: consumed by assembly and low-level ABI-sensitive code; comments encode caller/callee-save conventions. Main risk is namespace pollution in assembler/C hybrid contexts, but the file is otherwise straightforward reference material.

## `sources/bpf-next/arch/alpha/include/uapi/asm/resource.h`
- Purpose: overrides Alpha-specific `RLIMIT_*` numbering/order and defines `RLIM_INFINITY`.
- Dependencies/integration/risk/study notes: extends `asm-generic/resource.h`, so only the first four IDs and infinity encoding are arch-specific here. Risk is pure ABI compatibility: userland built against different resource numbering would mis-handle limits.

## `sources/bpf-next/arch/alpha/include/uapi/asm/setup.h`
- Purpose: exposes `COMMAND_LINE_SIZE` as `256` for Alpha boot/setup code.
- Dependencies/integration/risk/study notes: tiny but ABI/config relevant because bootloaders and kernel setup paths implicitly share this limit. Study note: this static cap is a likely constraint point when comparing Alpha boot argument handling with other architectures.

## `sources/bpf-next/arch/alpha/include/uapi/asm/sigcontext.h`
- Purpose: declares Alpha’s `struct sigcontext`, with general registers, FP state, trap arguments, and signal-stack metadata in an OSF/1-shaped layout.
- Dependencies/integration/risk/study notes: this is a frozen signal-frame ABI, not just an internal kernel struct. Mixed `long`, `unsigned long`, and pointer fields mean layout is width-sensitive; comments show compatibility intent was prioritized over minimalism.

## `sources/bpf-next/arch/alpha/include/uapi/asm/siginfo.h`
- Purpose: Alpha simply re-exports `asm-generic/siginfo.h`.
- Dependencies/integration/risk/study notes: no arch-local content beyond the include guard, so signal-info semantics are inherited wholesale. Study note: this file matters mainly because it confirms Alpha did not carry a divergent `siginfo_t` ABI here.

## `sources/bpf-next/arch/alpha/include/uapi/asm/signal.h`
- Purpose: defines Alpha signal numbers, `SA_*` flags, stack sizes, mask operations, and userspace-visible `sigaction`, `sigaltstack`, and legacy `sigstack`.
- Dependencies/integration/risk/study notes: intentionally diverges from i386 numbering for OSF/1 compatibility; includes `asm-generic/signal-defs.h` for shared pieces. Risk areas are ABI quirks (`NSIG == 32`, `SIGRTMIN == 32`, old libc header poking, `__user` pointers) and the nonportable signal numbering.

## `sources/bpf-next/arch/alpha/include/uapi/asm/socket.h`
- Purpose: defines Alpha socket option numbers, especially `SOL_SOCKET` and `SO_*` values kept compatible with OSF/1 where useful.
- Dependencies/integration/risk/study notes: depends on `linux/posix_types.h` and Alpha `sockios.h`; userland aliasing between `*_OLD` and `*_NEW` timestamp/timeout options is selected via word size and `time_t` width. This file is ABI-critical because numeric option values are externally observable and the time32/time64 transition logic is easy to get wrong.

## `sources/bpf-next/arch/alpha/include/uapi/asm/sockios.h`
- Purpose: declares socket ioctl numbers like `FIOGETOWN`, `SIOCGPGRP`, and old timestamp ioctls.
- Dependencies/integration/risk/study notes: relies on `_IOR/_IOW` and `pid_t` being available from include context rather than local includes. That loose dependency pattern is the main study point and risk: header ordering matters.

## `sources/bpf-next/arch/alpha/include/uapi/asm/stat.h`
- Purpose: provides Alpha `struct stat` and `struct stat64` layouts, including the legacy compact form and a wider form with nanosecond timestamps.
- Dependencies/integration/risk/study notes: layout is ABI, not implementation detail; the old `stat` uses 32-bit-ish device/inode fields while `stat64` expands them. Risk comes from mixed-width fields and silent incompatibility if libc/kernel disagree on which struct a syscall uses.

## `sources/bpf-next/arch/alpha/include/uapi/asm/statfs.h`
- Purpose: forces Alpha `statfs` words to `__u32` even though the architecture is 64-bit.
- Dependencies/integration/risk/study notes: then pulls in `asm-generic/statfs.h`. The comment is the key study note: Alpha is treated as an ABI outlier here, so filesystem tooling must not assume “64-bit arch means 64-bit statfs words.”

## `sources/bpf-next/arch/alpha/include/uapi/asm/swab.h`
- Purpose: supplies an Alpha-specific inline `__arch_swab32()` implementation using Alpha bit-manipulation helpers instead of a generic byte-swap.
- Dependencies/integration/risk/study notes: gated on `__GNUC__` and depends on `__kernel_inslh/__kernel_inswl` from arch compiler headers. Risk is maintenance complexity: the sequence is tuned around historical EV6 latency behavior and is hard to verify by inspection.

## `sources/bpf-next/arch/alpha/include/uapi/asm/sysinfo.h`
- Purpose: defines Alpha/OSF-style `getsysinfo`/`setsysinfo` selectors and unaligned-access control (`UAC_*`) bits.
- Dependencies/integration/risk/study notes: pure numeric ABI surface. Study note: the file documents which OSF/1 sysinfo subset Linux Alpha chose to preserve.

## `sources/bpf-next/arch/alpha/include/uapi/asm/termbits.h`
- Purpose: declares Alpha terminal mode types and flag values, plus `termios`, `termios2`, and `ktermios` layouts.
- Dependencies/integration/risk/study notes: includes `asm-generic/termbits-common.h`, but most numeric mode bits are arch-local ABI. Important detail: Alpha intentionally makes `termios`, `termios2`, and `ktermios` identical; this simplifies translation but freezes the layout.

## `sources/bpf-next/arch/alpha/include/uapi/asm/termios.h`
- Purpose: carries older tty compatibility structs (`sgttyb`, `tchars`, `ltchars`, `winsize`, `termio`) and the legacy `termio` control-character indices.
- Dependencies/integration/risk/study notes: depends on `asm/ioctls.h` and `asm/termbits.h`. Main risk is compatibility ambiguity: `_VEOF/_VMIN` and `_VEOL/_VTIME` intentionally share indices depending on canonical mode.

## `sources/bpf-next/arch/alpha/include/uapi/asm/types.h`
- Purpose: selects Alpha userspace integer model headers, preserving historical `l64` behavior unless `__SANE_USERSPACE_TYPES__` or `__KERNEL__` requests `ll64`.
- Dependencies/integration/risk/study notes: this is an ABI compatibility switch, not a normal type header. Study note: Alpha kept legacy userspace types after the kernel moved internally, so type-width assumptions need to be checked carefully in mixed headers.

## `sources/bpf-next/arch/alpha/include/uapi/asm/unistd.h`
- Purpose: defines Alpha syscall name aliases (`__NR_umount`, `__NR_osf_shmat`, `__NR_getpid/getuid/getgid`) and then includes `asm/unistd_32.h`.
- Dependencies/integration/risk/study notes: the aliases expose historical Alpha naming and “extra return value” syscalls. Risk is conceptual rather than mechanical: readers must remember that visible syscall names are not always the canonical generic ones.

## `sources/bpf-next/arch/alpha/kernel/Makefile`
- Purpose: selects the Alpha kernel object set and config-driven chipset/board/error-support composition.
- Dependencies/integration/risk/study notes: `obj-y` establishes the base architecture runtime, while `CONFIG_ALPHA_GENERIC` and many `CONFIG_ALPHA_*` switches choose chipset implementations and board files. Study note: this file is the quickest map of which source files participate in boot, PCI, SMP, error handling, console, and per-platform support.

## `sources/bpf-next/arch/alpha/kernel/asm-offsets.c`
- Purpose: emits assembly-visible offsets/sizes for `thread_info`, `pt_regs`, `switch_stack`, and machine-vector HAE fields.
- Dependencies/integration/risk/study notes: ties C struct layout directly to assembly in `entry.S` and other low-level code through `DEFINE()`. Any struct change without regenerating and auditing these offsets would break stack handling or HAE restore paths.

## `sources/bpf-next/arch/alpha/kernel/audit.c`
- Purpose: provides Alpha syscall audit classification tables and registers generic audit classes at init.
- Dependencies/integration/risk/study notes: depends on generic syscall class lists and Alpha `__NR_*` values; `audit_classify_syscall()` special-cases only open/openat/execve/openat2. `audit_classify_arch()` always returning `0` is notable: architecture tagging is effectively absent here, so this is a thin integration layer.

## `sources/bpf-next/arch/alpha/kernel/bugs.c`
- Purpose: exports sysfs vulnerability strings for Alpha CPUs under `CONFIG_SYSFS`.
- Dependencies/integration/risk/study notes: classification is a simple HWRPB/per-CPU type check for EV6-or-later and returns only `"Vulnerable"` or `"Not affected"` for meltdown and both Spectre variants. Risk is coarse-grained reporting: there is no mitigation-state awareness or finer CPU nuance.

## `sources/bpf-next/arch/alpha/kernel/console.c`
- Purpose: locates the VGA device/hose on multi-hose Alpha systems and rebinds the console to the correct hose when needed.
- Dependencies/integration/risk/study notes: uses PCI class scanning, HWRPB console metadata, hose lists, and `do_take_over_console()`. Risk points are the global mutable `alpha_vga` resource and implicit assumption that adding `hose->io_space->start` once yields the correct legacy VGA window.

## `sources/bpf-next/arch/alpha/kernel/core_cia.c`
- Purpose: implements CIA/PYXIS chipset support: PCI config-space access, DMA/IOMMU window setup, TBIA workarounds, SRM state preservation, arch init, PCI init, and machine-check decoding.
- Dependencies/integration/risk/study notes: built around `asm/core_cia.h`, Alpha machine-check state (`mcheck_expected/taken`), `alpha_mv`, `pci_isa_hose`, memblock, and custom `cia_ioremap` helpers. This is highly hardware-sensitive code: non-reentrant config cycles, explicit `mb()/draina()` sequencing, broken-TBIA probes/workarounds, and revision-specific DAC/window logic are all fragile but central to Alpha PCI/DMA bring-up.

## `sources/bpf-next/arch/alpha/kernel/core_irongate.c`
- Purpose: supports IRONGATE/AMD761 systems with PCI config ops, error clearing, special Albacore memory reservation, AGP setup disablement, and AGP-aware `ioremap/iounmap`.
- Dependencies/integration/risk/study notes: depends on IRONGATE register blocks, initrd relocation, memblock, AGP/GATT state, and Alpha remap helpers. Key risks are chipset-version branching, direct GATT walking in `irongate_ioremap()`, and explicit comments that AGPGART coherency is unresolved.

## `sources/bpf-next/arch/alpha/kernel/core_marvel.c`
- Purpose: brings up Marvel/IO7 systems: discovers IO7s, creates hoses, sets DMA windows, provides PCI config ops, PAL-mediated RTC access, custom I/O mapping, and AGP support.
- Dependencies/integration/risk/study notes: tightly linked to GCT parsing, IO7 CSR maps, PAL `cserve`, `alpha_agp_info`, scatter-gather arenas, and VGA hose logic. Study notes: this is the richest multi-hose implementation here, and the main risks are CSR magic values, vmalloc-backed remaps of SG PTEs, and several visible FIXMEs around console encoding and abort handling.

## `sources/bpf-next/arch/alpha/kernel/core_mcpcia.c`
- Purpose: implements MCPCIA multi-hose probing, sparse config-space access, DMA window setup, and machine-check/error reporting.
- Dependencies/integration/risk/study notes: depends on MCPCIA register macros, per-CPU machine-check bookkeeping, SMP, and generic PCI hose allocation. The design intentionally probes absent hoses via faulting reads, so correctness depends on subtle `mcheck_expected/taken/extra` coordination.

## `sources/bpf-next/arch/alpha/kernel/core_polaris.c`
- Purpose: provides a compact POLARIS implementation: config-space reads/writes through dense config space, single-hose init, direct-map parameters, and simple machine-check clearing.
- Dependencies/integration/risk/study notes: depends on `asm/core_polaris.h` and generic Alpha PCI/controller infrastructure. Study note: compared with CIA/Titan/Marvel, POLARIS has very little local complexity and appears to trust firmware for more setup.

## `sources/bpf-next/arch/alpha/kernel/core_t2.c`
- Purpose: handles T2 config-space access, DMA window programming, save/restore of console DMA/HAE state, and special multi-CPU machine-check handling.
- Dependencies/integration/risk/study notes: depends on T2 HAE registers, `iommu_arena_new`, Alpha mcheck globals, and precise barriers/delays. The standout risk is the “broadcast” machine-check model: the code tracks per-CPU and global expectation state and waits with `udelay(100)` to sort real faults from spurious follow-on checks.

## `sources/bpf-next/arch/alpha/kernel/core_titan.c`
- Purpose: initializes Titan PA chips/ports as multiple hoses, sets PCI windows, provides config/TBI/I/O-map helpers, and exposes Titan AGP operations.
- Dependencies/integration/risk/study notes: depends on Titan CChip/PAChip register layouts, SG arenas, VGA hose fixups, and AGP backend types. Risk is concentrated in saved window restoration, hose-index encoding, and SG-backed vmalloc remapping; this code is very stateful and console/firmware compatibility matters.

## `sources/bpf-next/arch/alpha/kernel/core_tsunami.c`
- Purpose: supports Tsunami/Typhoon systems with per-pchip hose init, config-space ops, DMA windows, direct `ioportmap/ioremap`, and machine-check clearing.
- Dependencies/integration/risk/study notes: depends on pchip/cchip CSR layouts, SG arenas, optional NXM probing code, and VGA hose selection. Study note: `align_entry` comments show real device quirks drove DMA setup; the implementation is simpler than Marvel/Titan but still hardware-specific.

## `sources/bpf-next/arch/alpha/kernel/core_wildfire.c`
- Purpose: probes Wildfire topology (QBB/PCA/hose maps), initializes hoses and PCI DMA windows, and provides Wildfire config-space and TBI operations.
- Dependencies/integration/risk/study notes: built around large topology masks/maps and many Wildfire CSR blocks. Main risks are raw register-signature probing, many globals encoding discovered topology, and an explicit `FIXME` in machine-check handling that PCI error clearing is incomplete.

## `sources/bpf-next/arch/alpha/kernel/entry.S`
- Purpose: Alpha’s core trap/syscall/context-switch assembly. It defines register save/restore macros, non-syscall entry points, syscall dispatch/trace/return logic, switch-stack helpers, FPU save/restore, and fork/sigreturn trampolines.
- Dependencies/integration/risk/study notes: coupled to `asm-offsets.c`, `struct pt_regs`/`switch_stack`, PAL calls, thread flags/status, and C helpers like `syscall_trace_enter/leave`. The most important study point is the hidden restart protocol: `regs->r1/r2` shadow/preserve syscall numbers, `SYSCALL_SKIP_RETURN_RESTART_GATE` fixes injected `nr == -1` behavior and controls restartability through `$18/$26`, and any stack-layout drift here would be catastrophic.

## `sources/bpf-next/arch/alpha/kernel/err_common.c`
- Purpose: generic machine-check/error-log support: memory/frame dumping, console data-log parsing, subpacket dispatch, timestamp printing, and registration of subpacket handlers/annotations.
- Dependencies/integration/risk/study notes: depends on HWRPB per-CPU console log pointers and the error-structure types declared in arch headers. Notable risk: both registration helpers only check duplicates while traversing `next != NULL`, so a duplicate matching the last node would not be rejected.

## `sources/bpf-next/arch/alpha/kernel/err_ev6.c`
- Purpose: decodes EV6 logout frames by parsing IBOX, MBOX, and CBOX state, classifying dispositions, and printing detailed fault context when needed.
- Dependencies/integration/risk/study notes: depends on EV6 machine-check frame layout, shared dump helpers, and register-display helpers. Study note: bit decoding is all local constant logic, so this file is the main human-readable map from PAL logout bits to cache/ECC/parity diagnoses.

## `sources/bpf-next/arch/alpha/kernel/err_ev7.c`
- Purpose: handles EV7/Marvel PAL logout subpackets, machine-check printing, and registration of annotation metadata for PAL subpacket dumps.
- Dependencies/integration/risk/study notes: integrates with the generic subpacket framework in `err_common.c` and relies on exact PAL subpacket class/type structure. Risk is strict framing assumptions: unknown or reordered PAL subpackets cause collection failure, and environmental packet indexing depends on helper logic not shown here.

## `sources/bpf-next/arch/alpha/kernel/err_impl.h`
- Purpose: shared internal error-handling declarations: annotation/handler structs, field-extraction macros, and cross-file prototypes for EV6/EV7/Marvel/Titan handlers.
- Dependencies/integration/risk/study notes: this is the glue header for the error-reporting subsystem. `EXTRACT`/`GEN_MASK` assume every decoded field follows the `__S`/`__M` naming convention, which is concise but brittle and entirely convention-driven.
