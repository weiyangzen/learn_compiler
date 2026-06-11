## `sources/binutils-gdb/gdb/MAINTAINERS`
Purpose: project governance and patch-routing metadata for GDB. It defines who can review, approve, commit, revert, and release changes, plus the trailer vocabulary (`Tested-By`, `Reviewed-By`, `Approved-By`, etc.) expected in commits.

Important symbols/configuration: the file encodes role classes (`Global Maintainers`, `Responsible Maintainers`, `Authorized Committers`, `Write After Approval`) and the “Obvious Fix Rule”. For architecture work, the relevant responsibility map is explicit: `aarch64` and `arm` list Luis Machado and Thiago Jung Bauermann; `FreeBSD` host/native lists John Baldwin; `GNU/Linux m68k` and other host/native areas are separately owned. It also notes `gdb_mbuild.sh` as the script to rebuild all listed targets.

Dependencies/integration role: this is not build-consumed code, but it is operationally important for any patch touching the AArch32/AArch64/Linux/FreeBSD files in this work item because it tells contributors who should review ABI, native, and target-dependent changes.

Risks: stale maintainer/contact data or outdated target status can misroute reviews and slow fixes. The file mixes policy with a very large roster, so it is easy to miss area ownership boundaries.

Study notes: treat this as process documentation, especially for target-specific changes. The architecture/OS split is important: ISA maintainers own `*-tdep.c`; native maintainers own ptrace/shared-library/ABI glue; host maintainers own cross-build health.

## `sources/binutils-gdb/gdb/Makefile.in`
Purpose: main generated make template for building, testing, installing, and regenerating GDB. It is the central integration point for target-dependent objects, optional feature modules, generated parsers, XML descriptors, docs, tests, and native platform fragments.

Important symbols/configuration:
- Toolchain/configure substitutions: `CC`, `CXX`, `CXX_DIALECT`, `DEPMODE`, `LIBTOOL`, `READLINE`, `BFD`, `LIBINTL`, `DEBUGINFOD_*`, `AMD_DBGAPI_*`, `PYTHON_CFLAGS`, `GUILE_CPPFLAGS`, `PTHREAD_*`.
- Source aggregation: `COMMON_SFILES`, `SUBDIR_*_SRCS`, `SELFTESTS_SRCS`, `DWARF2_SRCS`.
- Architecture/native linkage: `TARGET_OBS`, `ALL_64_TARGET_OBS`, `ALL_TARGET_OBS`, `NATDEPFILES`, `CONFIG_OBS`.
- AArch32/AArch64 relevance: `aarch32-tdep.c`, `aarch32-linux-nat.h`, `aarch64-fbsd-{nat,tdep}.c`, `aarch64-linux-nat.c`, and many related `arch/*`, `nat/*`, and `*-tdep.c` files are enumerated in header/source/object lists, which is how they enter tags, dependency tracking, and all-target builds.
- Generated artifacts: `init.c` from `make-init-c`, parser `.c` files from `.y`/`.l`, `xml-builtin.c` from `features/*.dtd`, `version.c`, `config.h`, `nm.h`, wrapper scripts (`gcore`, `gstack`, `gdb-add-index`, `gdb-gdb.py`, `gdb-gdb.gdb`).

Dependencies/integration role: ties GDB to `bfd`, `opcodes`, `libiberty`, `libctf`, `gdbsupport`, optional Python/Guile/Tcl/Tk stacks, and platform-specific nat fragments. It also injects generated headers early through `generated_files` and selects dep-tracking behavior based on `DEPMODE`.

Risks:
- This file is highly order-sensitive; comments explicitly require sorted lists.
- Missing new source/header entries can break builds, tags, header checks, or init registration.
- Feature coupling is broad: register/tls/sve/mte/gcs/fpmr files rely on configure-time macros and library availability.
- The AArch64 Linux code depends on nat helper headers and must also be reachable through `ALL_*_TARGET_OBS` / `HFILES_NO_SRCDIR` for all-target and header-check flows.

Study notes: when tracking “why didn’t my file build or ship?”, inspect `COMMON_OBS`, `DEPFILES`, `generated_files`, `CONFIG_SRC_SUBDIR`, and the install/test targets first. For ABI/native work, also note `iterate_over_regset_sections`-style code often needs matching core-file section handling elsewhere, but this Makefile is where the objects are actually wired in.

## `sources/binutils-gdb/gdb/aarch32-linux-nat.c`
Purpose: helper routines for moving 32-bit ARM Linux native register state between kernel/native buffers and GDB’s `regcache`, used when debugging AArch32 tasks from AArch64 Linux support.

Important symbols/configuration:
- `aarch32_gp_regcache_supply` / `aarch32_gp_regcache_collect`: marshal general registers and CPSR/PC.
- `aarch32_vfp_regcache_supply` / `aarch32_vfp_regcache_collect`: marshal VFP `D` registers and `FPSCR`.
- `arm_apcs_32` controls whether status comes from `ARM_CPSR_GREGNUM` or the older PC-carried form.
- `gdbarch_addr_bits_remove` sanitizes the PC before storing it into the cache.
- CPSR reserved bits 20..23 are masked on supply and preserved on collect.

Dependencies: `regcache.h`, ARM register-number definitions from `arm-tdep.h` / `arm-linux-tdep.h`, and address cleanup helpers from `arch/arm-linux.h`.

Integration role: `aarch64-linux-nat.c` uses these routines when `bits_per_word == 32`, avoiding duplicated compat-mode register packing logic.

Risks:
- The helpers mutate the input `regs` buffer in place when masking CPSR and cleaning PC; callers must not assume the original buffer remains untouched.
- Correctness depends on exact kernel layout assumptions: GP regs indexed by ARM regnum and VFP `FPSCR` stored at `32 * 8`.
- `arm_apcs_32` mismatches would map status/control state incorrectly.

Study notes: this is a narrow ABI translation layer, not full target logic. The critical detail is “AArch64 host, AArch32 inferior” compat handling.

## `sources/binutils-gdb/gdb/aarch32-linux-nat.h`
Purpose: declarations for the AArch32/Linux regcache marshalling helpers.

Important symbols/configuration: exposes four functions for GP and VFP supply/collect, with `arm_apcs_32` and `vfp_register_count` as the key control inputs.

Dependencies/integration role: included by `aarch64-linux-nat.c`; it provides the shared compat-mode interface between ARM register-layout knowledge and Linux native ptrace code.

Risks: no local includes or forward declarations beyond opaque use; consumers must already have `regcache`, `uint32_t`, and `gdb_byte` types visible through prior includes.

Study notes: minimal header, but the API shape shows that AArch32 support is intentionally factored as reusable helpers rather than a separate Linux nat target implementation.

## `sources/binutils-gdb/gdb/aarch32-tdep.c`
Purpose: lazy target-description provider for AArch32.

Important symbols/configuration:
- `static const_target_desc_up tdesc_aarch32_list[2];` caches two descriptions.
- `aarch32_read_description(bool tls)` indexes the cache by `tls` and calls `aarch32_create_target_description(tls)` on first use.

Dependencies: `gdbsupport/common-regcache.h` for `const_target_desc_up`, and `arch/aarch32.h` for target-description construction.

Integration role: consumers such as `aarch64-linux-nat.c` can select an AArch32 description dynamically for compat-mode inferiors without reconstructing XML/tdesc state repeatedly.

Risks:
- Cache is process-global static state with only two variants; if future AArch32 feature dimensions are added beyond `tls`, this design must expand.
- Assumes `bool` cleanly indexes `[0,1]`.

Study notes: this is a tiny but important “description selector”; the real register layout is hidden behind `aarch32_create_target_description`.

## `sources/binutils-gdb/gdb/aarch32-tdep.h`
Purpose: public declaration for obtaining the AArch32 target description.

Important symbols/configuration: `const target_desc *aarch32_read_description (bool tls);`

Dependencies/integration role: lets other target/native code request the cached description without exposing construction details. In this work item, Linux nat code uses it to identify 32-bit inferiors on AArch64 hosts.

Risks: the interface only exposes TLS as a feature toggle, so callers cannot express any richer AArch32 feature matrix through this API.

Study notes: useful as an indicator that AArch32 description variability is currently limited and centrally managed.

## `sources/binutils-gdb/gdb/aarch64-fbsd-nat.c`
Purpose: FreeBSD native target for AArch64, covering ptrace register access, runtime target-description selection, and optionally hardware breakpoint/watchpoint integration via `dbreg`.

Important symbols/configuration:
- `aarch64_fbsd_nat_target` derives from `fbsd_nat_target` or `aarch64_nat_target<fbsd_nat_target>` depending on `HAVE_DBREG`.
- Register IO: `fetch_registers`, `store_registers` call `fetch_register_set` / `store_register_set` for `PT_GETREGS`, `PT_SETREGS`, `PT_GETFPREGS`, `PT_SETFPREGS`, and use `NT_ARM_TLS` when `tdep->has_tls()`.
- `read_description()` chooses features at runtime from `have_regset(..., NT_ARM_TLS)`.
- Under `HAVE_DBREG`, debug-register lifecycle methods include `probe_debug_regs`, `post_startup_inferior`, `post_attach`, `low_new_fork`, `low_delete_thread`, `low_prepare_to_resume`, plus stop classification helpers.
- Global/static state: `debug_regs_probed` and `aarch64_debug_pending_threads`.

Dependencies: FreeBSD ptrace and machine reg headers, `fbsd-nat.h`, `inf-ptrace.h`, `aarch64-nat.h` hardware-point helpers, `aarch64-fbsd-tdep.h` regsets, and `aarch64-tdep.h` feature/tdep accessors.

Integration role:
- Bridges FreeBSD kernel register formats into GDB regsets defined in `aarch64-fbsd-tdep.c`.
- Hooks the target into GDB via `INIT_GDB_FILE` and `add_inf_child_target`.
- Synchronizes per-process mirrored debug-register state with per-thread kernel state before resume.

Risks:
- `stopped_by_hw_breakpoint()` checks for `EXCP_WATCHPT_EL0` and then returns `!stopped_by_watchpoint()`, so classification depends on address matching against mirrored watchpoint state; unusual kernel signaling could blur HW breakpoint vs watchpoint reporting.
- `debug_regs_probed` is global, so capability probing is effectively one-shot for the process lifetime.
- The non-`HAVE_DBREG` stub `aarch64_notify_debug_reg_change` uses `gdb_assert(true)`, i.e. it never trips even if miscalled; that hides misuse rather than flagging it.
- Correctness depends on mirroring breakpoint/watchpoint state across forks because the kernel clears child debug registers.

Study notes: the design splits generic AArch64 hw-point bookkeeping into `aarch64-nat.h` helpers and keeps FreeBSD-specific ptrace/register encodings here.

## `sources/binutils-gdb/gdb/aarch64-fbsd-tdep.c`
Purpose: FreeBSD/AArch64 target-dependent ABI glue: register maps/regsets, signal-frame unwinding, core-file regset enumeration, TLS access, and OSABI initialization.

Important symbols/configuration:
- Regcache maps: `aarch64_fbsd_gregmap`, `aarch64_fbsd_fpregmap`, `aarch64_fbsd_tls_regmap`.
- Signal-frame constants: `AARCH64_SIGFRAME_UCONTEXT_OFFSET`, `AARCH64_UCONTEXT_MCONTEXT_OFFSET`, `AARCH64_MCONTEXT_FPREGS_OFFSET`, `AARCH64_MCONTEXT_FLAGS_OFFSET`, `AARCH64_MCONTEXT_FLAG_FP_VALID`.
- Unwinder: `aarch64_fbsd_sigframe_init` plus `aarch64_fbsd_sigframe` instruction pattern for `sigreturn`.
- Regsets: `aarch64_fbsd_gregset`, `aarch64_fbsd_fpregset`, `aarch64_fbsd_tls_regset`; TLS supply/collect rebases through `tdep->tls_regnum_base`.
- Core/native integration: `aarch64_fbsd_iterate_over_regset_sections`, `aarch64_fbsd_core_read_description`.
- TLS access: `aarch64_fbsd_get_thread_local_address`.
- ABI hook: `aarch64_fbsd_init_abi`.

Dependencies: `gdbarch`, `fbsd-tdep`, `aarch64-tdep`, `solib-svr4`, `target`, `trad-frame`, `tramp-frame`, `extract-store-integer`, `inferior`, and BFD section lookup.

Integration role:
- Defines the register set layout consumed by native FreeBSD code and core-file readers.
- Installs FreeBSD-specific unwinding and shared-library behavior.
- Enables TLS lookups only when the chosen AArch64 feature set includes TLS support.

Risks:
- Signal-frame offsets are hard-coded ABI knowledge; kernel/userland layout drift would break unwinding.
- TLS regset handling assumes a single `tpidr` register and correct `tls_regnum_base`.
- `target_fetch_registers` is called during TLS-address resolution, so TLS access depends on live register fetch succeeding.

Study notes: this is the ABI-definition half of FreeBSD support; pair it with `aarch64-fbsd-nat.c` to see kernel transport vs architectural meaning.

## `sources/binutils-gdb/gdb/aarch64-fbsd-tdep.h`
Purpose: FreeBSD/AArch64 regset constants and extern declarations shared between native/core-file code and the ABI implementation.

Important symbols/configuration:
- `AARCH64_FBSD_SIZEOF_GREGSET`, `AARCH64_FBSD_SIZEOF_FPREGSET`, `AARCH64_FBSD_SIZEOF_TLSREGSET`.
- Extern regsets: `aarch64_fbsd_gregset`, `aarch64_fbsd_fpregset`, `aarch64_fbsd_tls_regset`.

Dependencies/integration role: includes `regset.h`; used by FreeBSD native code to size and identify `.reg`, `.reg2`, and `.reg-aarch-tls` data.

Risks: size macros encode ABI packing assumptions (`34 * X_REGISTER_SIZE`, `33 * V_REGISTER_SIZE`); any kernel layout change requires coordinated updates.

Study notes: this header is the compact ABI contract between regset producers/consumers.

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
