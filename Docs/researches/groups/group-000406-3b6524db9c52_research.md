## `sources/binutils-gdb/gdbserver/linux-arm-low.cc`
- Purpose: ARM/Linux `gdbserver` low-level target implementation. It binds `linux_process_target` hooks for PC access, software breakpoint encoding, syscall trap decoding, next-PC calculation, register-set selection, and ARM hardware breakpoint/watchpoint management.
- Important symbols/configuration: `arm_target`; `arm_linux_hwbp_cap` populated via `PTRACE_GETHBPREGS`; fixed per-process/per-thread mirrors in `arch_process_info` and `arch_lwp_info`; `MAX_BPTS`/`MAX_WPTS` capped at 32; `arm_regmap` and `arm_regsets` define legacy ptrace register access; HWCAP feature bits drive target-description selection.
- Dependencies: heavy use of `linux-low.h`, ARM helpers from `arch/arm*.h`, AArch32/Linux target-description helpers, ptrace requests (`PTRACE_GET/SETVFPREGS`, `PTRACE_GET/SETHBPREGS`, `PTRACE_GETREGSET`), and memory/register helpers like `collect_register`, `supply_register`, `target_read_memory`.
- Integration role: this is the architecture bridge between generic `gdbserver` process/thread control and ARM kernel ABI details. It decides whether to use `regs_info_aarch32` or legacy `regs_info_arm`, chooses the correct tdesc from detected FP/NEON/IWMMXT features, and defers actual debug-register writes until `low_prepare_to_resume`.
- Risks: hardware watchpoints are constrained to power-of-two lengths and to one hardware window; unsupported shapes fail with `-2`. Capability counts above 32 trigger `internal_error`. Watchpoint detection depends on Linux `SIGTRAP`/`TRAP_HWBKPT` conventions and `si_errno` sign. The code assumes specific kernel ptrace behavior around VFP support and old-vs-new fork inheritance of debug registers.
- Study notes: focus on `arm_linux_hw_point_initialize`, `low_prepare_to_resume`, `arm_read_description`, and `get_next_pcs_syscall_next_pc`. Those four areas explain most ABI-sensitive behavior: encoding hardware debug control words, deferred register programming, feature-driven tdesc selection, and ARM/OABI/EABI syscall stepping including `sigreturn`.

## `sources/binutils-gdb/gdbserver/linux-arm-tdesc.cc`
- Purpose: lazy cache for ARM/Linux target descriptions keyed by floating-point feature class.
- Important symbols/configuration: `tdesc_arm_list[ARM_FP_TYPE_INVALID]`; `arm_linux_read_description` creates descriptors with `arm_create_target_description(fp_type, false)` and Linux OSABI; expedited registers are fixed to `"r11"`, `"sp"`, `"pc"`.
- Dependencies: `linux-arm-tdesc.h`, `tdesc.h`, and `arch/arm.h` for `arm_fp_type` and descriptor construction.
- Integration role: called by `linux-arm-low.cc` after runtime feature detection so the rest of `gdbserver` can use a stable `target_desc *` representing the register file layout.
- Risks: `arm_linux_get_tdesc_fp_type` only recognizes descriptors from this cache; any externally created ARM tdesc returns `ARM_FP_TYPE_INVALID`. The cache is process-global static state.
- Study notes: this file is intentionally narrow. The key takeaway is that ARM FP register layout is abstracted through descriptor identity, not recomputed from register names each time.

## `sources/binutils-gdb/gdbserver/linux-arm-tdesc.h`
- Purpose: declares the ARM/Linux target-description API used by the low-level ARM backend.
- Important symbols/configuration: `arm_linux_read_description(arm_fp_type)` and `arm_linux_get_tdesc_fp_type(const target_desc *)`.
- Dependencies: only `arch/arm.h` is included here, so the header is a thin ABI boundary around `arm_fp_type` and opaque `target_desc`.
- Integration role: shared contract between ARM runtime feature probing and target-description consumers.
- Risks: none visible beyond the implicit requirement that callers pass descriptors originating from the ARM tdesc cache.
- Study notes: useful as the narrow interface summary for the larger descriptor logic in `linux-arm-tdesc.cc`.

## `sources/binutils-gdb/gdbserver/linux-csky-low.cc`
- Purpose: CSKY/Linux `gdbserver` low-level target implementation, mainly for register transfer, PC access, software breakpoints, and target-description setup.
- Important symbols/configuration: `csky_target`; large `csky_regmap` for ptrace/user register offsets; software breakpoint opcodes `0x1464` and `0x14641464`; regset marshaling helpers for `struct pt_regs` and `struct user_fp`; regsets use `NT_PRSTATUS` and `NT_FPREGSET`.
- Dependencies: `linux-low.h`, `tdesc.h`, `gdb_proc_service.h`, `<asm/ptrace.h>`, `<elf.h>`, and `arch/csky.h`. TLS lookup relies on `PTRACE_GETREGSET` and `regset.tls`.
- Integration role: provides the CSKY-specific glue for register I/O and tdesc initialization. It populates both vector (`vr*`) and floating (`fr*`) registers from the same `user_fp` payload, reflecting kernel ABI packing.
- Risks: only software breakpoints are advertised (`supports_z_point_type` accepts `Z_PACKET_SW_BP` only), while hardware single-step is reported as supported with no extra logic shown here. `low_cannot_fetch/store_register` index directly into `csky_regmap` with no visible bounds check. The file header comment incorrectly says “MIPS specific,” which is a maintenance hazard.
- Study notes: read `csky_fill_pt_gregset`/`csky_store_pt_gregset` first to understand the ABI mapping, then `low_arch_setup` and `sw_breakpoint_from_kind` for debugger-visible behavior.

## `sources/binutils-gdb/gdbserver/linux-i386-ipa.cc`
- Purpose: x86/Linux in-process agent support for tracepoints, not the normal remote-process target. It handles fast-tracepoint register decoding, trampoline buffer setup, and IPA target-description lookup.
- Important symbols/configuration: `i386_gdb_regnum`; `i386_ft_collect_regmap` mapping fast-tracepoint frame layout to GDB register order; `initialize_fast_tracepoint_trampoline_buffer`; `get_ipa_tdesc`; `alloc_jump_pad_buffer`.
- Dependencies: `tracepoint.h`, `gdbsupport/x86-xstate.h`, and x86 Linux tdesc helpers. It also depends on `/proc/sys/vm/mmap_min_addr` and executable `mmap`.
- Integration role: supplies regcache population from jump-tracepoint raw buffers, prebuilds all i386 IPA tdsecs from xstate bitmaps, and allocates code buffers for trampoline/jump-pad patching.
- Risks: trampoline setup explicitly wants RWX memory, including a `MAP_FIXED` allocation below 64 KiB, so hardened kernels may reject it. Raw register extraction uses direct casts from byte buffers, which assumes compatible alignment/endian/layout. `gdbserver_xmltarget` is only a compatibility placeholder.
- Study notes: the most ABI-relevant parts are the fast-tracepoint register map and the low-64K trampoline optimization. `get_ipa_tdesc` shows how the in-process agent chooses among x86 XSAVE-based register layouts.

## `sources/binutils-gdb/gdbserver/linux-ia64-low.cc`
- Purpose: IA-64/Linux `gdbserver` low-level target focused on register mapping and special-case fetches for architecturally fixed registers.
- Important symbols/configuration: `ia64_target`; huge `ia64_regmap` from GDB register numbers to `asm/ptrace_offsets.h` slots; `ia64_num_regs = 462`; special handling for `gr0`, `fr0`, and `fr1` in `low_fetch_register`; target description comes from auto-generated `tdesc_ia64`.
- Dependencies: `linux-low.h`, `<asm/ptrace_offsets.h>`, and auto-generated register-description code (`init_registers_ia64`, `tdesc_ia64`).
- Integration role: bridges generic register access to IA-64 ptrace offsets while synthesizing architecturally constant registers that the kernel does not expose directly.
- Risks: `sw_breakpoint_from_kind` and `low_breakpoint_at` are deliberately unimplemented and abort via `gdb_assert_not_reached`, so breakpoint insertion/recognition must be handled elsewhere or this backend is incomplete in the visible subset. Many registers map to `-1`, but `low_cannot_fetch/store_register` both return `false`, so correct behavior depends on surrounding generic register-access code respecting the map.
- Study notes: the key learning point is the split between “kernel-exposed by offset” and “architecturally known constant” registers. This backend is mostly a register-layout adapter, not a full feature implementation.

## `sources/binutils-gdb/gdbserver/linux-loongarch-low.cc`
- Purpose: LoongArch/Linux `gdbserver` low-level target with regset support plus deferred hardware breakpoint/watchpoint handling.
- Important symbols/configuration: `loongarch_target`; `arch_process_info` contains `loongarch_debug_reg_state`; regset helpers for GPR/FPR/LSX/LASX/LBT state; breakpoint encoding `05 00 2a 00` with fixed length 4; optional regsets keyed by `NT_LARCH_LSX`, `NT_LARCH_LASX`, and `NT_LARCH_LBT`.
- Dependencies: `linux-low.h`, `tdesc.h`, `arch/loongarch.h`, ELF/common constants, and native helpers from `nat/loongarch-*.h` for debug-register capacity, state mutation, and per-thread resume handling.
- Integration role: combines generic Linux process control with LoongArch-specific regset layouts and native debug-register logic. Insert/remove operations update the mirrored `debug_reg_state`; actual kernel programming happens later in `low_prepare_to_resume` via `loongarch_linux_prepare_to_resume`.
- Risks: `low_cannot_fetch_register` and `low_cannot_store_register` are intentionally unimplemented and will assert if the framework uses the wrong path. Watchpoint stop detection relies on both `PTRACE_GETSIGINFO` and a secondary address match against mirrored state. `low_new_fork` blindly copies the parent debug-register mirror, assuming later cleanup will normalize kernel state.
- Study notes: concentrate on the regset packing helpers and the deferred debug-register workflow (`low_insert_point`/`low_remove_point`/`low_prepare_to_resume`). This file’s core pattern is “mirror state in process memory, then synchronize on resume,” which matches how many Linux hw-point backends avoid immediate per-thread ptrace churn.
