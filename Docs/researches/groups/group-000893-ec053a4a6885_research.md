## `sources/bpf-next/arch/sparc/kernel/traps_64.c`
- Purpose: central sparc64 trap/exception implementation for TL0/TL1 faults, software traps, FPU traps, unaligned/memory faults, machine-check/ECC paths, and trap-block initialization.
- Important symbols/config: `struct tl1_traplog`, `bad_trap*()`, `{spitfire,sun4v}_{insn,data}_access_exception*()`, `is_no_fault_exception()`, `die_if_kernel()`, `trap_block[]`, `trap_init()`. Feature-gated branches include `CONFIG_PCI`, `CONFIG_DEBUG_BUGVERBOSE`, and platform selection via `tlb_type`.
- Dependencies/integration: tightly coupled to trap-table assembly labels (`tl0_*`, `tl1_*`), exception tables for kernel uaccess fixups, FPU emulation helpers (`handle_popc`, `handle_ldf_stq`, `vis_emul`, `do_mathemu`), hypervisor/sun4v error queues, and low-level cache/MMU ASIs.
- Risks/study notes: this file mixes synchronous fault delivery, fatal machine-check recovery, and runtime trap-vector patching; correctness depends on exact trap type numbers, `pt_regs` layout, `thread_info` offsets, and cache/error-register sequencing. The Cheetah/Jalapeno error paths are especially stateful and worth reading alongside the trap vectors they patch.

## `sources/bpf-next/arch/sparc/kernel/tsb.S`
- Purpose: TSB miss handling and TLB reload fast paths for sparc64, plus helper entry points for TSB insert/flush, context switching, copying, and initialization.
- Important symbols/config: `tsb_miss_{dtlb,itlb}`, `tsb_miss_page_table_walk`, `tsb_reload`, `tsb_do_fault`, `__tsb_insert`, `tsb_flush`, `__tsb_context_switch`, `copy_tsb`, `tsb_init`, `NGtsb_init`. Huge-page logic is conditional on `CONFIG_HUGETLB_PAGE || CONFIG_TRANSPARENT_HUGEPAGE`.
- Dependencies/integration: depends on `asm/tsb.h` macros (`TSB_LOAD_QUAD`, `TSB_WRITE`, `USER_PGTABLE_WALK_TL1`, etc.), trap-block per-CPU fields, hypervisor patch sections (`.sun4v_*`), and C handlers such as `do_sparc64_fault()` and `hugetlb_setup()`.
- Risks/study notes: this is TLB-miss path code, so register conventions and patch-site semantics are ABI-critical. The sun4u/sun4v split is partly done by runtime patching, and hugepage allocation from trap context is a subtle integration point.

## `sources/bpf-next/arch/sparc/kernel/ttable_32.S`
- Purpose: defines the 32-bit SPARC trap table, mapping trap numbers to handlers/macros for faults, interrupts, syscalls, breakpoints, and window management.
- Important symbols/config: `_start`, `trapbase`, `t_*` labels, `LINUX_SYSCALL_TRAP`, `BREAKPOINT_TRAP`, `GETPSR_TRAP`; `CONFIG_SMP` adds replicated per-CPU tables `trapbase_cpu1..3`.
- Dependencies/integration: relies on architecture trap-entry macros (`TRAP_ENTRY`, `SRMMU_TFAULT`, `WINDOW_SPILL`, `WINDOW_FILL`, `BAD_TRAP`) and on C/asm handlers named here.
- Risks/study notes: this file is effectively part of the SPARC32 trap ABI. The many `BAD_TRAP()` entries make the explicit trap-number map easy to audit; verify any handler changes against these exact vector slots.

## `sources/bpf-next/arch/sparc/kernel/ttable_64.S`
- Purpose: defines the sparc64 TL0/TL1 trap tables, including normal faults, MMU miss/protection paths, IRQs, mondos, syscalls, probe traps, and machine-check placeholders.
- Important symbols/config: exported vector labels `tl0_icpe`, `tl1_icpe`, `tl0_fecc`, `tl0_cee`, `tl0_iae`, `tl0_dae`, etc.; `CONFIG_SMP`, `CONFIG_KGDB`, and included miss/prot fragments (`itlb_miss.S`, `dtlb_miss.S`, `dtlb_prot.S`).
- Dependencies/integration: `cheetah_ecache_flush_init()` in `traps_64.c` patches several of these labels at runtime; sun4v miss handlers and probe traps align with C code in `uprobes.c` and trap helpers in `traps_64.c`.
- Risks/study notes: trap numbers, save/no-save variants, and TL1 behavior must stay synchronized with `pt_regs`, notifier types, and runtime vector patching. The exported trap-vector symbols are not optional bookkeeping; they are patch targets.

## `sources/bpf-next/arch/sparc/kernel/una_asm_32.S`
- Purpose: fast assembly helpers for handling 32-bit kernel unaligned integer loads/stores by bytewise emulation.
- Important symbols/config: `__do_int_store`, `do_int_load`, `retl_efault`, and explicit `__ex_table` entries for every faultable byte access.
- Dependencies/integration: called from `unaligned_32.c`; exception-table fixups convert access faults into `-EFAULT` instead of recursive traps.
- Risks/study notes: semantics are big-endian byte assembly/disassembly, and size handling is limited to the cases the C decoder emits. The extable mapping is the key reason these helpers are safe in fault-prone kernel paths.

## `sources/bpf-next/arch/sparc/kernel/una_asm_64.S`
- Purpose: sparc64 unaligned integer load/store helpers with explicit ASI selection and fault-tolerant byte access.
- Important symbols/config: `__do_int_store`, `do_int_load`, `%asi` save/restore, `__ex_table` fixups to `__retl_efault`.
- Dependencies/integration: used by `unaligned_64.c`, which passes decoded ASIs and handles endian swapping around these helpers.
- Risks/study notes: correctness depends on restoring `%asi` on all paths and on the caller matching size/endianness rules. The load helper also supports the widened 64-bit path used by SPARC64 unaligned emulation.

## `sources/bpf-next/arch/sparc/kernel/unaligned_32.c`
- Purpose: SPARC32 unaligned access trap handling, with a fast in-kernel emulation path for ordinary integer loads/stores and signal delivery for user faults.
- Important symbols/config: instruction decoders (`decode_direction`, `decode_access_size`, `decode_signedness`), register-window helpers, `compute_effective_address()`, `kernel_unaligned_trap()`, `user_unaligned_trap()`.
- Dependencies/integration: depends on `una_asm_32.S`, exception-table fixups, perf software fault accounting, and window/register access conventions.
- Risks/study notes: kernel support intentionally excludes FP and atomic-style cases (`dir == both`); those escalate hard. `maybe_flush_windows()` is a strong clue that register-window state is part of the unaligned ABI, not just an implementation detail.

## `sources/bpf-next/arch/sparc/kernel/unaligned_64.c`
- Purpose: richer sparc64 unaligned/emulation layer covering integer accesses, ASI-aware byte order, `POPC`, `LDF/STQ`, no-fault loads, and special misaligned FP load/store traps.
- Important symbols/config: `decode_asi()`, `compute_effective_address()`, `kernel_unaligned_trap()`, `handle_popc()`, `handle_ldf_stq()`, `handle_ld_nf()`, `handle_lddfmna()`, `handle_stdfmna()`.
- Dependencies/integration: used directly from trap handlers in `traps_64.c`, relies on `una_asm_64.S`, FPU save/restore helpers, `sun4v_data_access_exception()`/`spitfire_data_access_exception()`, and thread flags like `TIF_32BIT`.
- Risks/study notes: ASI normalization and endian fixups are easy places for subtle bugs. This file also bridges multiple trap classes: illegal instruction emulation, unaligned access, and no-fault alternate-space semantics.

## `sources/bpf-next/arch/sparc/kernel/uprobes.c`
- Purpose: SPARC uprobe backend for software breakpoints, XOL single-stepping, and notifier integration.
- Important symbols/config: `arch_uprobe_copy_ixol()`, `arch_uprobe_analyze_insn()`, `arch_uprobe_skip_sstep()`, `arch_uprobe_pre_xol()`, `arch_uprobe_post_xol()`, `uprobe_trap()`, `arch_uprobe_exception_notify()`, `arch_uretprobe_hijack_return_addr()`.
- Dependencies/integration: tied to trap numbers `0x173/0x174` exposed in `ttable_64.S`, generic uprobes core callbacks, and SPARC branch/delay-slot semantics.
- Risks/study notes: `arch_uprobe_analyze_insn()` currently accepts everything visible here, so the backend leans on runtime fixups rather than front-loaded rejection. The delay-slot annul-bit rewrite in `arch_uprobe_copy_ixol()` is the main SPARC-specific correctness detail.

## `sources/bpf-next/arch/sparc/kernel/urtt_fill.S`
- Purpose: common fixup path when user return-from-trap fill handling needs to re-enter the kernel and dispatch a fault/misalignment/data-access path.
- Important symbols/config: `user_rtt_fill_fixup_common`, per-CPU/context reload, `FAULT_CODE_WINFIXUP`, sun4v patch sites, and conditional dispatch on `%g3`.
- Dependencies/integration: calls `do_sparc64_fault()`, `sun4v_do_mna()`, `mem_address_unaligned()`, `sun4v_data_access_exception()`, `spitfire_data_access_exception()`, and assumes exact `thread_info`/`pt_regs` offsets.
- Risks/study notes: this code rewrites `%tl`, `%pstate`, global level, and saved fault metadata by hand. It is worth studying with the trap entry/return code, because its safety assumptions are mostly implicit.

## `sources/bpf-next/arch/sparc/kernel/utrap.S`
- Purpose: dispatches user-installed trap handlers (`utraps`) or falls back to `bad_trap`.
- Important symbols/config: `utrap_trap`, `TI_UTRAPS`, `invoke_utrap`, trap-level save/restore of `%tstate/%tpc/%tnpc`.
- Dependencies/integration: depends on thread-local utrap table setup elsewhere and on `bad_trap()` in `traps_64.c`.
- Risks/study notes: the handler rewrites `%tnpc` directly and uses a `save` to build handler context. It is small, but it is on the user trap ABI boundary.

## `sources/bpf-next/arch/sparc/kernel/vio.c`
- Purpose: sun4v virtual I/O bus implementation: device matching, hotplug/modalias, MDESC discovery, device creation/removal, IRQ setup, and bus registration.
- Important symbols/config: `vio_match_device()`, `vio_device_probe/remove()`, `vio_create_one()`, `vio_vdev_node()`, `vio_fill_channel_info()`, `vio_set_intr()`, `vio_init()`, `vio_bus_type`, MDESC notifiers for `"virtual-device-port"` and `"domain-services-port"`.
- Dependencies/integration: uses MDESC APIs, OF node lookup, Linux driver core, and sun4v hypervisor helpers like `sun4v_build_virq()` and `sun4v_vintr_set_valid()`.
- Risks/study notes: device identity mixes MDESC node info, cfg-handle, and OBP node association. One visible code risk is `vio_init()` returning `err` after successful setup even though `err` was last set to `-ENODEV`, which looks inconsistent with expected initcall success behavior.

## `sources/bpf-next/arch/sparc/kernel/viohs.c`
- Purpose: handshake/state-machine layer for LDOM virtual I/O over LDC, negotiating version, attributes, descriptor rings, and RDX readiness.
- Important symbols/config: `vio_link_state_change()`, `vio_control_pkt_engine()`, `process_{ver,attr,dreg,dunreg,rdx}*()`, `vio_validate_sid()`, `vio_send_sid()`, `vio_ldc_{alloc,free,send}()`, `vio_port_up()`, `vio_driver_init()`.
- Dependencies/integration: depends on `struct vio_driver_state`, `ldc_*` transport calls, VIO message formats, per-device ops (`send_attr`, `handle_attr`, `handshake_complete`), and timer-based reconnect.
- Risks/study notes: handshake failure aggressively tears down local state; `vio_conn_reset()` is a stub; SID validation includes a Solaris interoperability workaround that changes behavior by device class. Read this as a protocol engine, not just utility code.

## `sources/bpf-next/arch/sparc/kernel/visemul.c`
- Purpose: software emulation for VIS instructions not implemented by some hardware, mainly user-mode SIMD/pixel operations.
- Important symbols/config: opcode constants (`FPACK*`, `FMUL*`, `FCMP*`, `EDGE*`, `ARRAY*`, `BMASK`, `BSHUFFLE`), helpers like `edge()`, `array()`, `pformat()`, `pmul()`, `pcmp()`, and top-level `vis_emul()`.
- Dependencies/integration: called from `do_illegal_instruction()` in `traps_64.c`; uses user register-window access, FPU state (`FPUSTATE`), `gsr`, and perf emulation-fault accounting.
- Risks/study notes: the implementation assumes user mode (`BUG_ON` on privileged state) and directly mutates integer condition codes for `EDGE*` variants. This file is a compact reference for SPARC VIS semantics as actually emulated by Linux.

## `sources/bpf-next/arch/sparc/kernel/vmlinux.lds.S`
- Purpose: linker script for sparc32/sparc64 kernel images, fixing absolute early-boot layout and collecting runtime patch sections.
- Important symbols/config: `INITIAL_ADDRESS`, `TEXTSTART`, `swapper_pg_dir`, `jiffies` aliasing, `ASSERT((swapper_tsb == ...))` on sparc64, section blocks for `.sun4v_*`, `.tsb_*_patch`, `.popc_*_patch`, `.sun_m7_*_patch`, and per-CPU/init sections.
- Dependencies/integration: layout assumptions are consumed by early assembly and runtime patchers; exception tables, init sections, percpu placement, and special patch metadata all originate here.
- Risks/study notes: this file is ABI-critical for early boot and self-modifying patch code. The named patch sections are a useful map of all runtime instruction rewriting facilities in this subset.

## `sources/bpf-next/arch/sparc/kernel/windows.c`
- Purpose: C-side support for SPARC32 register window management, especially flushing buffered user windows back to user stack memory.
- Important symbols/config: `flush_user_windows()`, `synchronize_user_stack()`, `try_to_clear_window_buffer()`, `shift_window_buffer()`.
- Dependencies/integration: relies on `thread_info` window-buffer fields (`w_saved`, `rwbuf_stkptrs`, `reg_window`), `copy_to_user()`, and low-level trap/flush behavior.
- Risks/study notes: failures while syncing buffered windows can leave the task with forced signals (`SIGILL`) or retained buffered state. This is housekeeping code, but it sits directly on the SPARC register-window ABI.

## `sources/bpf-next/arch/sparc/kernel/winfixup.S`
- Purpose: sparc64 fixup handlers for invalid user stack pointers during window spill/fill, including misaligned (`mna`) and data-access (`dax`) variants.
- Important symbols/config: `spill_fixup*`, `fill_fixup*`, `winfix_mna`, `winfix_dax`, thread-info fields like `TI_WSAVED`, `TI_RWIN_SPTRS`, `TI_REG_WINDOW`, and fault-code synthesis.
- Dependencies/integration: interacts with `do_sparc64_fault()`, `mem_address_unaligned()`, `{sun4v,spitfire}_data_access_exception()`, and trap-return code.
- Risks/study notes: it manually serializes 32-bit vs 64-bit register windows and rewrites `%cwp/%tnpc`. Any offset drift between assembly constants and C structs would be catastrophic here.

## `sources/bpf-next/arch/sparc/kernel/wof.S`
- Purpose: SPARC32 window overflow trap handler, deciding whether to spill to user stack, kernel stack, or per-thread overflow buffers.
- Important symbols/config: `spill_window_entry`, patched `spnwin_patch*` sites for 7-window CPUs, `TI_UWINMASK`, `TI_W_SAVED`, buffered-window save logic, and `spwin_srmmu_stackchk`.
- Dependencies/integration: depends on trap-entry register conventions, MMU no-fault probing via SRMMU control registers, and C fallback `window_overflow_fault`.
- Risks/study notes: this is extremely stateful trap code with trap globals, live WIM rotation, and mixed user/kernel paths. The no-fault MMU probe trick is a central mechanism and a major audit point.

## `sources/bpf-next/arch/sparc/kernel/wuf.S`
- Purpose: SPARC32 window underflow trap handler, loading missing register windows from stack or escalating when the user stack is invalid.
- Important symbols/config: `fill_window_entry`, patched `fnwin_patch*` sites, `fwin_from_{kernel,user}`, `srmmu_fwin_stackchk`, and `window_underflow_fault` fallback.
- Dependencies/integration: uses the same trap-entry/WIM conventions as overflow handling, plus MMU no-fault probing to validate user stack readability.
- Risks/study notes: the handler temporarily occupies several windows while reconstructing the correct one, so understanding the O/W/T/I window comments is essential. Like `wof.S`, this is fragile control-flow glue, not generic assembly.

## `sources/bpf-next/arch/sparc/lib/GENbzero.S`
- Purpose: generic sparc64 `memset`/`bzero`/`clear_user` implementations plus a runtime patcher that rewrites legacy entry points to branch here.
- Important symbols/config: `GENmemset`, `GENbzero`, `GENclear_user`, `generic_patch_bzero`, `EX_ST` extable wrapper, and `GEN_DO_PATCH` branch-patching macro.
- Dependencies/integration: uses `%asi`-based stores, `__ex_table` fixups to `__retl_o1_asi`, and rewrites symbols such as `memset`, `__bzero`, and `__clear_user`.
- Risks/study notes: this is both a library routine and self-patching code. The distinction between normal kernel stores (`ASI_P`) and `clear_user` with `ASI_AIUS` is the key integration detail.
