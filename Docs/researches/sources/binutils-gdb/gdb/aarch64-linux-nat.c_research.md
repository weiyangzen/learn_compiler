# Research: sources/binutils-gdb/gdb/aarch64-linux-nat.c

Source group: `group-000272-60f4a37a7f58`
Grouped report: `Docs/researches/groups/group-000272-60f4a37a7f58_research.md`

## `sources/binutils-gdb/gdb/aarch64-linux-nat.c`
Purpose: Linux native target for AArch64, including compat AArch32 handling, dynamic target-description selection, ptrace-based register access for many AArch64 feature regsets, hardware watchpoints, TLS lookup for `libthread_db`, siginfo conversion, SVE/SME-aware per-thread architecture selection, and MTE memory-tag support.

Important symbols/configuration:
- `aarch64_linux_nat_target` derives from `aarch64_nat_target<linux_nat_target>`.
- Core register transport helpers:
  - GP/FP compat-aware: `fetch_gregs_from_thread`, `store_gregs_to_thread`, `fetch_fpregs_from_thread`, `store_fpregs_to_thread`.
  - Extended features: `fetch/store_sveregs`, `fetch/store_za`, `fetch/store_zt`, `fetch_pauth_masks`, `fetch/store_mteregs`, `fetch/store_tlsregs`, `fetch/store_gcsregs`, `fetch/store_fpmr`.
- Dispatchers:
  - `aarch64_fetch_registers` / `aarch64_store_registers`
  - `aarch32_fetch_registers` / `aarch32_store_registers`
  - target methods `fetch_registers` / `store_registers` choose by `bits_per_word`.
- Runtime feature discovery in `read_description()`:
  - 32-bit detection via `PTRACE_GETREGSET` on `NT_ARM_VFP`
  - AArch64 features from `linux_get_hwcap()` / `linux_get_hwcap2()`, `aarch64_sve_get_vq`, `aarch64_za_get_svq`, `aarch64_tls_register_count`, `supports_zt_registers`
  - feature flags include `pauth`, `gcs`, `gcs_linux`, `mte`, `tls`, `sme2`, `fpmr`.
- Other integration points:
  - `fill_gregset` / `supply_gregset`, `fill_fpregset` / `supply_fpregset`
  - `ps_get_thread_area`
  - `low_siginfo_fixup` for 32-bit compat siginfo conversion
  - `thread_architecture` for per-thread VQ/SVQ-sensitive gdbarch lookup
  - `supports_memory_tagging`, `fetch_memtags`, `store_memtags`, `is_address_tagged`
  - `low_init_process` eagerly probes hardware debug capacity
  - `INIT_GDB_FILE` registers the target and initializes hw breakpoints.

Dependencies: extensive coupling to AArch64/ARM tdep layers, nat helpers for SVE/SME/MTE/PAuth/GCS/FPMR/debug regs, Linux nat core, ptrace headers, ELF note constants, CLI support, auxv/HWCAP helpers, and `aarch32-*` helpers for compat mode.

Integration role:
- This is the live-kernel bridge for Linux AArch64 debugging.
- It chooses between AArch32 and AArch64 register models at runtime.
- It maps kernel regsets/notes to regcache and target descriptions, enabling core GDB features such as TLS lookup, tagged memory, vector-length-sensitive architecture selection, and hardware watchpoints.

Risks:
- Feature handling is scattered across many note types and helper layers; missing one register family in fetch/store or `read_description()` can desynchronize the active tdesc from actual kernel state.
- `thread_architecture()` can create alternate `gdbarch` instances when VQ/SVQ change; consumers must tolerate per-thread architecture variance.
- The 32-bit detection heuristic is “`NT_ARM_VFP` succeeds”; that is pragmatic but kernel-behavior dependent.
- Some regsets are effectively read-only (`PAuth`) or conditionally valid (`ZA`, `ZT`, SVE/SSVE), so invalid assumptions can lead to partial register state.
- MTE tag presence checks go through `gdbarch_tagged_address_p`, with a comment noting this currently relies on `smaps`-based logic rather than ptrace.
- Several paths use `perror_with_name` on ptrace failure, so failures are fatal/user-visible rather than silently degraded.

Study notes: this file is best understood as a dispatcher over multiple register families and execution modes. The main conceptual split is:
- AArch32 compat transport via `aarch32-linux-nat.*`
- Base AArch64 GP/FP regsets
- Optional feature regsets keyed by HWCAP and per-thread vector state
- Native stop/debug/TLS/memtag services layered on top of Linux ptrace.
