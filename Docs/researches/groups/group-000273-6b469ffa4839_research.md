## `sources/binutils-gdb/gdb/aarch64-linux-tdep.c`
Purpose: Linux OSABI layer for AArch64 in GDB. This file wires Linux-specific unwinding, core-file register notes, TLS lookup, SystemTap operand parsing, syscall canonicalization for record/replay, MTE/GCS helpers, and ABI hook registration.

Important symbols/configuration:
- Signal-frame layout constants such as `AARCH64_RT_SIGFRAME_UCONTEXT_OFFSET`, `AARCH64_SIGCONTEXT_RESERVED_OFFSET`, and per-context magic values like `AARCH64_SVE_MAGIC`, `AARCH64_ZA_MAGIC`, `AARCH64_GCS_MAGIC`, `AARCH64_FPMR_MAGIC`.
- `struct aarch64_linux_sigframe` is the central parsed model for Linux signal trampolines, including optional SVE/SME/SME2/TLS/GCS/FPMR payload locations and feature flags.
- `aarch64_linux_read_signal_frame_info` parses the reserved `sigcontext` extension chain, including `extra_context` redirection, then validates illegal combinations such as ZT without ZA.
- `aarch64_linux_sigframe_init` and `aarch64_linux_sigframe_prev_arch` drive unwinding. They restore GPRs, FPSIMD, SVE, SME/ZA/ZT, TPIDR2, GCS, FPMR, and synthesize a previous-frame `gdbarch` when vector lengths differ.
- Regset/core-note helpers: `aarch64_linux_iterate_over_regset_sections`, `aarch64_linux_core_read_description`, `aarch64_use_target_description_from_corefile_notes`, and the SVE/SSVE/ZA/ZT supply/collect functions.
- Linux extras: `aarch64_linux_get_tls_dtv_addr`, `aarch64_linux_tagged_address_p`, GCS shadow-stack hooks, MTE memtag section create/fill/decode helpers, and `aarch64_linux_report_signal_info`.
- Process record/replay pieces: visible syscall enum, `aarch64_canonicalize_syscall`, `aarch64_linux_get_syscall_number`, `aarch64_linux_syscall_record`, and the large `aarch64_linux_record_tdep` ABI-size table.
- `aarch64_linux_init_abi` is the integration point registering all hooks on the architecture.

Dependencies:
- Heavy coupling to generic GDB arch/unwind/regcache APIs (`gdbarch`, `trad_frame`, `tramp_frame`, `regset`, `record-full`, `linux-record`).
- AArch64 feature/model helpers from `aarch64-tdep.h` and `arch/aarch64-*` headers for SVE/SME/MTE/PAuth/GCS/FPMR.
- Linux ABI/kernel note conventions via BFD sections and auxv (`bfd_get_section_by_name`, `linux_get_hwcap`, `linux_get_hwcap2`).
- TLS uses SVR4/glibc/musl helpers.

Integration role:
- This is the Linux personality for AArch64 GDB. It bridges kernel/user ABI details into GDB’s abstract register, unwinder, corefile, and process-record interfaces.
- It also mediates dynamic architectural shape: SVE/SME vector lengths can vary per frame or per core file, so this file reconstructs the correct target description instead of trusting fixed notes.

Risks:
- The file hard-codes kernel signal-frame and note layouts; kernel ABI drift would break unwinding or core-note decoding.
- Optional-feature interactions are subtle: SVE vs SSVE, ZA vs ZT, GCS partial contexts, big-endian SIMD byte order, and target-description selection all have correctness traps.
- Several code paths trust size/header fields from target/core data; malformed inputs can trigger warnings/errors or partial register availability.
- The selftest appears to contain an assignment in `SELF_CHECK (addr = ...)` rather than a comparison, so the test may not validate what it intends.
- `std::pow` is used for ZA byte sizes; that is unusual for integer sizing and worth checking for type/rounding assumptions, even though current sizes are small.

Study notes:
- Read in layers: signal unwinding first, then regset/core-note handling, then record/replay and MTE/GCS/TLS hooks.
- Track `tdep->has_*` gates carefully; most behavior is feature-conditional.
- The most important abstractions are “parse Linux layout into `aarch64_linux_sigframe`” and “translate between Linux note formats and GDB regcache.”

## `sources/binutils-gdb/gdb/aarch64-linux-tdep.h`
Purpose: tiny header exposing Linux AArch64 regset sizes and exported regset descriptors.

Important symbols/configuration:
- `AARCH64_LINUX_SIZEOF_GREGSET` = 34 x-register-sized slots: X0-X30, SP, PC, PSTATE.
- `AARCH64_LINUX_SIZEOF_FPREGSET` = 33 vector-sized slots: V0-V31 plus FPCR/FPSR packed into a padded layout.
- Declares `aarch64_linux_gregset` and `aarch64_linux_fpregset`.

Dependencies:
- Uses `regset.h` and register-size macros from the broader AArch64 target headers.

Integration role:
- Shared contract between Linux AArch64 regset producers/consumers, especially native/corefile code.

Risks:
- These size macros encode Linux ABI layout assumptions. If kernel/user note layouts change, users of these constants will silently mis-size transfers.

Study notes:
- This header is only the public surface; the real behavior lives in `aarch64-linux-tdep.c`.

## `sources/binutils-gdb/gdb/aarch64-nat.c`
Purpose: native AArch64 breakpoint/watchpoint support shared by native targets. It manages per-process debug-register mirror state and hooks common insert/remove logic into GDB.

Important symbols/configuration:
- `static std::unordered_map<pid_t, aarch64_debug_reg_state> aarch64_debug_process_state` stores per-process hardware debug state outside inferiors.
- State helpers: `aarch64_lookup_debug_reg_state`, `aarch64_get_debug_reg_state`, `aarch64_remove_debug_reg_state`.
- Hardware capability gate: `aarch64_can_use_hw_breakpoint` checks `aarch64_num_wp_regs` / `aarch64_num_bp_regs` and intentionally returns `1` once the class is supported, because overlap sharing is delegated to lower-level logic.
- Breakpoint/watchpoint entry points call `aarch64_handle_breakpoint` / `aarch64_handle_watchpoint` with the current `inferior_ptid.pid ()`.
- `add_show_debug_regs_command` adds a maintenance toggle for debug-register tracing.
- `aarch64_initialize_hw_point` registers that command.

Dependencies:
- Depends on `nat/aarch64-hw-point.h` for register-state type, capacity globals, region logic, low-level insert/remove handlers, and debug-display helpers.
- Uses `gdbarch_breakpoint_from_pc` to normalize instruction breakpoint placement.

Integration role:
- This is the shared native glue used by concrete AArch64 native targets to expose hardware break/watchpoint functionality without duplicating state management.

Risks:
- State is keyed only by `pid_t`; correctness depends on all lifecycle paths calling `aarch64_remove_debug_reg_state`.
- `can_use_hw_breakpoint` is intentionally optimistic; actual failure is deferred to lower layers.
- `cond` parameters for watchpoints are ignored here, so conditional handling must exist elsewhere or not be supported at this layer.

Study notes:
- Pair this file with `nat/aarch64-hw-point.h`/implementation to understand real slot packing, overlap sharing, and stop-detection behavior.

## `sources/binutils-gdb/gdb/aarch64-nat.h`
Purpose: public/native interface for AArch64 hardware breakpoint/watchpoint support plus a target mixin.

Important symbols/configuration:
- Declares process-state accessors and hardware breakpoint/watchpoint helpers.
- `template <typename BaseTarget> struct aarch64_nat_target` overrides target methods:
  - `can_use_hw_breakpoint`
  - `region_ok_for_hw_watchpoint`
  - `insert_watchpoint` / `remove_watchpoint`
  - `insert_hw_breakpoint` / `remove_hw_breakpoint`

Dependencies:
- Includes `breakpoint.h`, `nat/aarch64-hw-point.h`, and `target.h`.

Integration role:
- Lets a native target inherit `aarch64_nat_target<BaseTarget>` and automatically gain common AArch64 watchpoint/breakpoint behavior.

Risks:
- The mixin covers insertion/removal but not every possible debug-stop hook; users still need the rest of the native target plumbing.
- ABI/API coupling to `nat/aarch64-hw-point.h` is tight.

Study notes:
- This header is the reuse mechanism; `aarch64-nat.c` is the shared implementation behind it.

## `sources/binutils-gdb/gdb/aarch64-newlib-tdep.c`
Purpose: minimal OSABI specialization for AArch64 Newlib targets.

Important symbols/configuration:
- `aarch64_newlib_init_abi` only sets `tdep->jb_pc = 11`, defining the longjmp jump-buffer slot that holds the saved PC.
- `INIT_GDB_FILE` registers the handler for `GDB_OSABI_NEWLIB`.

Dependencies:
- Uses `gdbarch`, `aarch64_gdbarch_tdep`, and OSABI registration.

Integration role:
- Supplies the Newlib personality on top of generic AArch64 support, but only for longjmp unwinding visible here.

Risks:
- Extremely thin file; if Newlib ABI differences grow, this file is where missing target-specific hooks would have to be added.
- `jb_pc` is a magic register index assumption.

Study notes:
- This file is a useful contrast with the Linux variant: same architecture, almost no OS-specific behavior.

## `sources/binutils-gdb/gdb/aarch64-ravenscar-thread.c`
Purpose: AArch64 Ravenscar task/thread support by defining how saved task context buffers map onto GDB register numbers.

Important symbols/configuration:
- `aarch64_context_offsets[]` maps register numbers to offsets inside a Ravenscar task context block.
  - Many caller-saved GPRs (`X0`-`X18`) are `NO_OFFSET`.
  - Saved callee-saved GPRs start at `X19`.
  - `PC` reuses the LR offset because task switch is synchronous.
  - SIMD/FPU state has fixed offsets for `V0`-`V31`, `FPSR`, `FPCR`.
- `V_INIT_OFFSET` marks an offset relevant to vector/FPU initialization state.
- `static struct ravenscar_arch_ops aarch64_ravenscar_ops (...)` packages the mapping and FPU metadata.
- `register_aarch64_ravenscar_ops` installs those ops into `gdbarch`.

Dependencies:
- Depends on Ravenscar support framework (`ravenscar-thread.h`) plus AArch64 register numbering from `aarch64-tdep.h`.

Integration role:
- Enables Ravenscar-aware thread/task inspection for AArch64 bare-metal/runtime environments by teaching GDB how to reconstruct registers from saved Ada task contexts.

Risks:
- The offset table is pure ABI knowledge: any runtime/context-layout mismatch breaks register recovery.
- Large regions of state are marked unavailable by design (`NO_OFFSET`), so analyses must tolerate partial frames.
- The “PC is LR” rule is specific to synchronous task switching and can be wrong outside that convention.

Study notes:
- This file is mostly data, not logic. The main thing to study is which registers Ravenscar actually preserves and how that shapes debugging fidelity.

## `sources/binutils-gdb/gdb/aarch64-ravenscar-thread.h`
Purpose: declaration surface for registering AArch64 Ravenscar operations.

Important symbols/configuration:
- Declares `register_aarch64_ravenscar_ops (struct gdbarch *gdbarch)`.

Dependencies:
- Only forward-declares `gdbarch`.

Integration role:
- Used by architecture initialization code to opt into the Ravenscar thread-context mapping defined in the `.c` file.

Risks:
- None beyond the correctness of the installed ops.

Study notes:
- Minimal header; all substantive behavior is in `aarch64-ravenscar-thread.c`.
