## `sources/binutils-gdb/gdb/ppc-linux-tdep.c`
- Purpose: main GNU/Linux PowerPC OSABI layer for GDB. It binds Linux-specific ABI rules, regset layouts, sigtramp unwinding, PLT/trampoline skipping, core-note handling, TLS lookup, process record/replay, and target-description registration for 32-bit/64-bit PPC.
- Important symbols/config:
  - `ppc_linux_memory_remove_breakpoint`: Linux/PPC-specific breakpoint removal that only restores shadow bytes if the trap instruction is still present, protecting self-modifying/PLT-initialized code.
  - `ppc_linux_return_value`: 32-bit Linux struct return override; all structs/unions return in memory except 8/16-byte vectors.
  - `ppc_skip_trampoline_code`, `ppc_linux_ilp32_svr4_solib_ops::in_dynsym_resolve_code`: PLT and resolver detection for 32-bit Linux.
  - Many `regcache_map_entry`/`regset` objects define Linux ptrace/core layouts for GPR/FPR/VMX/VSX/PPR/DSCR/TAR/EBB/PMU/HTM and checkpointed HTM notes.
  - `ppc_linux_iterate_over_regset_sections`, `ppc_linux_core_read_description`: emit and infer ELF core-note sections based on visible target features.
  - `ppc_linux_init_abi`: central hook installer; sets long-double behavior, syscall XML, solib ops, TLS methods, record/replay hooks, displaced stepping, trap/orig_r3 extra regs, etc.
- Dependencies: heavily layered on `ppc-tdep.h`, `ppc64-tdep.h`, Linux/SVR4 solib code, target descriptions from `features/rs6000/*.c`, regcache/regset helpers, TLS helpers, record/replay, DWARF/frame unwind, and ELF/BFD APIs.
- Integration role: this is the Linux-facing glue between generic PowerPC register/ABI machinery and GDB’s per-OS `gdbarch` hooks. `INIT_GDB_FILE` registers the OSABI for `bfd_arch_powerpc`, `bfd_mach_ppc64`, and `bfd_arch_rs6000`, then initializes multiple Linux target descriptions.
- Risks:
  - Very large manual ABI matrix with many hardcoded offsets/sizes and kernel note layouts; easy to regress.
  - `if (tdep->ppc_ctar_regnum)` uses truthiness instead of a sentinel check like `!= -1`; with `-1`-as-absent conventions elsewhere, this is error-prone.
  - `ppc_canonicalize_syscall` is a hand-maintained syscall remap table with architecture/version assumptions.
  - Signal trampoline offsets and TLS constants are hardcoded and libc/kernel sensitive.
- Study notes: read this file as feature clusters: breakpoint handling, return ABI, PLT skipping, regset definitions, sigtramp unwinding, syscall/process-record, ELFv2/symbol tweaks, TLS, then `ppc_linux_init_abi`.

## `sources/binutils-gdb/gdb/ppc-linux-tdep.h`
- Purpose: public Linux/PPC interface for regsets and Linux-only extra register numbers.
- Important symbols/config:
  - Regset accessors: `ppc_linux_gregset`, `ppc_linux_fpregset`, `ppc_linux_vrregset`, `ppc_linux_vsxregset`, `ppc_linux_cgprregset`, `ppc_linux_cvmxregset`.
  - Extra register numbers `PPC_ORIG_R3_REGNUM` and `PPC_TRAP_REGNUM` extend the base PPC register file for syscall restart handling.
  - `ppc_linux_trap_reg_p` gates whether those Linux-only registers are actually present/usable.
  - Extern `regset` objects expose optional Linux note sections for PPR/DSCR/TAR/EBB/PMU/HTM.
- Dependencies: depends on base numbering and `PPC_NUM_REGS` from `ppc-tdep.h`.
- Integration role: lets other GDB PPC/Linux code consume Linux-specific regset descriptors without duplicating layout logic.
- Risks/study notes: the header encodes the convention that Linux-specific pseudo/extra registers live above the generic PPC register block; callers must still check presence via `ppc_linux_trap_reg_p`.

## `sources/binutils-gdb/gdb/ppc-netbsd-nat.c`
- Purpose: native ptrace backend for NetBSD/PowerPC, plus kernel-VM PCB register reconstruction.
- Important symbols/config:
  - `ppc_nbsd_nat_target`: overrides `fetch_registers`/`store_registers`.
  - `getregs_supplies` and `getfpregs_supplies`: decide whether a requested regnum is covered by `PT_GETREGS` or `PT_GETFPREGS`.
  - `fetch_registers`/`store_registers`: call `ptrace`, then bridge through `ppcnbsd_gregset`/`ppcnbsd_fpregset` via generic PPC supply/collect helpers.
  - `ppcnbsd_supply_pcb`: reconstructs a stopped kernel thread from `struct pcb`, `switchframe`, and `callframe`.
- Dependencies: NetBSD machine headers (`reg.h`, `frame.h`, `pcb.h`), generic ptrace infrastructure, `ppc-netbsd-tdep.h` regsets, `bsd-kvm`.
- Integration role: OS-native target implementation for live debugging and kernel crash/KVM inspection on NetBSD/powerpc.
- Risks:
  - Assumes FPU registers exist; it asserts on non-FPU PPC variants.
  - PCB reconstruction is tightly coupled to kernel frame layouts.
  - `ptrace` paths always round-trip through full reg structs even for single-register stores.
- Study notes: pair this with `ppc-netbsd-tdep.c`; this file is runtime transport, while the tdep file defines layouts and ABI behavior.

## `sources/binutils-gdb/gdb/ppc-netbsd-tdep.c`
- Purpose: NetBSD/PowerPC OSABI description for core-note layout, return-value rules, and signal trampoline unwinding.
- Important symbols/config:
  - `ppcnbsd_gregset` / `ppcnbsd_fpregset`: NetBSD regset descriptors using `ppcnbsd_reg_offsets`.
  - `ppcnbsd_iterate_over_regset_sections`: emits `.reg` and `.reg2` notes with fixed sizes `148` and `264`.
  - `ppcnbsd_return_value`: forces `ppc_sysv_abi_broken_return_value`; comment says NetBSD ABI behavior changed and is “broken”.
  - `ppcnbsd_sigtramp_cache_init`, `ppcnbsd_sigtramp`, `ppcnbsd2_sigtramp`: unwind two NetBSD sigtramp variants using stack offsets and saved register arrays.
  - `ppcnbsd_init_abi`: installs return convention, SVR4 solib ops, regset iterator, and signal unwinders.
- Dependencies: generic PPC ABI helpers, NetBSD OSABI glue, regcache/regset, tramp/trad frame unwinders, SVR4 solib support.
- Integration role: supplies the PPC-specific half of NetBSD support used by both core-file decoding and native target code.
- Risks:
  - Hardcoded trampoline instruction sequences and stack offsets are OS-version specific.
  - Return-value behavior is intentionally non-ideal and follows historical compiler/OS breakage.
  - `ppcnbsd_reg_offsets` is file-local `static`, while the header declares it `extern`; that interface mismatch is worth checking.
- Study notes: the OSABI layer is small; the most important content is the intentional ABI deviation and sigtramp layout knowledge.

## `sources/binutils-gdb/gdb/ppc-netbsd-tdep.h`
- Purpose: declaration header for NetBSD/PowerPC regset data shared with native code.
- Important symbols/config:
  - Exposes `ppcnbsd_reg_offsets`.
  - Exposes `ppcnbsd_gregset` and `ppcnbsd_fpregset`.
- Dependencies: relies on `struct ppc_reg_offsets` from generic PPC headers and `struct regset`.
- Integration role: allows native target code to reuse the same layout definitions as core/OSABI code.
- Risks/study notes: the header promises a globally visible `ppcnbsd_reg_offsets`, so it should be cross-checked against the definition strategy in `ppc-netbsd-tdep.c`.

## `sources/binutils-gdb/gdb/ppc-obsd-nat.c`
- Purpose: native ptrace backend for OpenBSD/PowerPC, with conditional support for older systems where FP regs live in `PT_GETREGS`.
- Important symbols/config:
  - `ppc_obsd_nat_target`: live fetch/store implementation.
  - `getfpregs_supplies`: only compiled when `PT_GETFPREGS` exists; same FPU-presence assertion pattern as NetBSD.
  - `fetch_registers`/`store_registers`: always move GPRs through `ppcobsd_gregset`; FP path either piggybacks on `gregset` or uses dedicated `fpregset`.
  - `ppcobsd_supply_pcb`: reconstructs kernel context from OpenBSD `pcb`, `switchframe`, `callframe`.
  - `INIT_GDB_FILE`: populates `ppcobsd_reg_offsets`/`ppcobsd_fpreg_offsets` from native struct `offsetof` values and registers the KVM target.
- Dependencies: OpenBSD machine headers, ptrace, `ppc-obsd-tdep.h`, `obsd-nat.h`, `bsd-kvm`.
- Integration role: runtime/native half of OpenBSD support; it populates offsets directly from host headers instead of fixed constants.
- Risks:
  - Compile-time `#ifdef PT_GETFPREGS` means behavior changes materially across host versions.
  - Mixed old/new FP handling increases supply/collect complexity.
  - PCB unwind assumes specific kernel stack frame organization.
- Study notes: unlike NetBSD/OpenBSD tdep files, this one derives offsets with `offsetof`, which is safer for native builds.

## `sources/binutils-gdb/gdb/ppc-obsd-tdep.c`
- Purpose: OpenBSD/PowerPC OSABI layer for core-note layout, regset conversion, long-double/return ABI policy, and sigtramp unwinding.
- Important symbols/config:
  - `ppcobsd_supply_gregset` / `ppcobsd_collect_gregset`: OpenBSD `.reg` note contains both GPR and FPR data in one block, so these wrap both generic PPC supply/collect paths.
  - `ppcobsd_gregset` / `ppcobsd_fpregset`, `ppcobsd_iterate_over_regset_sections`: expose `.reg` size `412`.
  - `ppcobsd_sigtramp_frame_sniffer`: identifies random-page sigtramp code by scanning page-aligned memory for `li r0,SYS_sigreturn; sc`.
  - `ppcobsd_sigtramp_frame_cache`: derives saved-register addresses from the first sigtramp instruction’s stack adjustment.
  - `ppcobsd_init_abi`: sets 64-bit `long double` as IEEE double, uses broken SysV return convention, installs SVR4 solib ops and sigtramp unwinder.
- Dependencies: generic frame/unwind utilities, integer extraction helpers, regset/regcache, `ppc-obsd-tdep.h`, SVR4 solib support.
- Integration role: OSABI-side decode/unwind logic for OpenBSD, complementing the native ptrace file.
- Risks:
  - Sigtramp detection is heuristic: fixed `4096` page size plus a small list of hardcoded offsets.
  - The fallback init block appears wrong: when initializing `ppcobsd_fpreg_offsets`, it writes into `ppcobsd_reg_offsets` fields instead. That is a visible maintenance/bug risk.
  - Core-note handling only emits `.reg`, reflecting OpenBSD’s packed layout assumptions.
- Study notes: this file is a good example of how GDB builds custom unwinders when symbol names are unreliable or randomized.

## `sources/binutils-gdb/gdb/ppc-obsd-tdep.h`
- Purpose: declaration header for OpenBSD/PowerPC offset tables, regsets, and combined gregset helpers.
- Important symbols/config:
  - Exposes `ppcobsd_reg_offsets` and `ppcobsd_fpreg_offsets`.
  - Exposes `ppcobsd_gregset` and `ppcobsd_fpregset`.
  - Declares `ppcobsd_supply_gregset` / `ppcobsd_collect_gregset`, which are special because OpenBSD’s general note may also carry FP state.
- Dependencies: `struct regset`, `struct regcache`, and generic PPC offset types.
- Integration role: shared surface between native code and OSABI/core-note code.
- Risks/study notes: consumers need to know that “gregset” here may include floating-point payload too; it is not a pure GPR-only layout.

## `sources/binutils-gdb/gdb/ppc-ravenscar-thread.c`
- Purpose: maps Ada Ravenscar runtime task-context layouts onto GDB PowerPC registers.
- Important symbols/config:
  - `powerpc_context_offsets[]`: sparse register-to-offset table for standard PPC Ravenscar contexts.
  - `e500_context_offsets[]`: alternate sparse table for e500/SPE targets, including upper GPR halves and `FSCR`.
  - `ppc_ravenscar_powerpc_ops` / `ppc_ravenscar_e500_ops`: `ravenscar_arch_ops` instances built from those tables.
  - `register_ppc_ravenscar_ops` / `register_e500_ravenscar_ops`: install the chosen ops on a `gdbarch`.
- Dependencies: `ravenscar-thread.h` framework, PPC register numbering from `ppc-tdep.h`.
- Integration role: target-specific adapter so generic Ravenscar thread support can read saved task contexts on PPC.
- Risks:
  - Layouts are entirely hardcoded offsets; no validation or versioning is visible here.
  - `NO_OFFSET` sparse entries mean incomplete register restoration is intentional and must match runtime save conventions.
- Study notes: this file is mostly data tables; understanding it requires knowing how `ravenscar_arch_ops` interprets an offset array.

## `sources/binutils-gdb/gdb/ppc-ravenscar-thread.h`
- Purpose: minimal public declarations for installing Ravenscar/PPC support.
- Important symbols/config:
  - `register_ppc_ravenscar_ops`
  - `register_e500_ravenscar_ops`
- Dependencies: only `struct gdbarch`.
- Integration role: lets architecture-init code opt into standard PPC or e500 Ravenscar context handling.
- Risks/study notes: no policy here; all behavior lives in the `.c` offset tables.

## `sources/binutils-gdb/gdb/ppc-sysv-tdep.c`
- Purpose: core SysV ABI implementation for PowerPC function calls and return values, covering 32-bit SysV, 64-bit ELFv1/ELFv2, vector ABIs, OpenCL ABI, soft-float, decimal float, and hidden return buffers.
- Important symbols/config:
  - `ppc_sysv_use_opencl_abi`: opt-in based on `DW_CC_GDB_IBM_OpenCL`.
  - `ppc_sysv_abi_push_dummy_call`: 32-bit argument marshalling into GPR/FPR/vector regs and stack, including GCC-vs-ABI quirks.
  - `do_ppc_sysv_return_value`, `ppc_sysv_abi_return_value`, `ppc_sysv_abi_broken_return_value`: 32-bit return handling with toggles for GCC’s historical misalignment bug.
  - `convert_code_addr_to_desc_addr`: ELFv1 helper mapping code addresses back to function descriptors.
  - `ppc64_aggregate_candidate` / `ppc64_elfv2_abi_homogeneous_aggregate`: classify ELFv2 homogeneous aggregates.
  - `ppc64_sysv_abi_push_param`, `ppc64_sysv_abi_push_dummy_call`, `ppc64_sysv_abi_return_value`: 64-bit ABI implementation with descriptor/TOC handling and homogeneous aggregate/vector cases.
  - `ppc_sysv_get_return_buf_addr`: uses DWARF `DW_OP_entry_value` / call-site info to recover hidden struct-return buffer addresses.
- Dependencies: generic type/value/regcache APIs, `target_float_convert`, DWARF/call-site machinery, language traits, PPC arch state in `ppc_gdbarch_tdep`.
- Integration role: this is the cross-OS ABI core that Linux/NetBSD/OpenBSD tdep files select or wrap.
- Risks:
  - Very dense decision tree across scalar/vector/decimal/complex/OpenCL/soft-float/ELFv1/ELFv2 cases.
  - Many comments explicitly document compiler non-conformance; behavior is intentionally a blend of ABI spec and GCC reality.
  - Structure passing/returning depends on padding/alignment rules and dynamic-length exclusions.
- Study notes: split reading into four passes: 32-bit call setup, 32-bit return logic, 64-bit call setup, 64-bit return logic. The homogeneous aggregate helpers are the key ELFv2-specific branch point.

## `sources/binutils-gdb/gdb/ppc-tdep.h`
- Purpose: primary shared PPC target-definition header for GDB.
- Important symbols/config:
  - Declares the main ABI entry points from `ppc-sysv-tdep.c`.
  - Defines `ppc_reg_offsets` and all generic regset supply/collect helpers.
  - Defines `ppc_gdbarch_tdep`, which carries PPC wordsize, ABI modes, register numbers, optional feature presence, simulator mappings, built-in vector types, and syscall-record hook.
  - Enumerates core register numbers including Altivec/VSX/SPE/PPR/DSCR/TAR/EBB/PMU/HTM/checkpointed registers.
  - Defines `ppc_insn_pattern` and instruction-pattern helpers used for trampoline matching.
  - Defines `ppc_inferior_data` with optional displaced-step buffers.
- Dependencies: `gdbarch.h`, target descriptions, and many consumers across PPC OSABI/native files.
- Integration role: this is the central contract that lets generic PPC logic and OS-specific backends share register numbering, feature flags, and ABI hooks.
- Risks:
  - Heavy reliance on `-1` sentinel register numbers; all callers must check presence correctly.
  - Fixed numeric register allocation means Linux-specific extensions and HTM pseudo-registers must stay globally consistent.
  - `ppc_gdbarch_tdep` is large and stateful; feature interactions are spread across many source files.
- Study notes: this header is the map for the whole PPC port. Read it before following any OS-specific file.

## `sources/binutils-gdb/gdb/ppc64-tdep.c`
- Purpose: common PPC64 support focused on PLT/trampoline decoding, ELFv1 function descriptors, and minimal-symbol adjustments.
- Important symbols/config:
  - Instruction-construction macros (`insn_d`, `insn_ds`, `insn_xfx`, `prefix`, etc.) encode matcher constants for PPC64 linkage stubs.
  - Twelve `ppc64_standard_linkage*` pattern tables cover multiple ELFv1/ELFv2 and Power10 PC-relative PLT stub variants.
  - `ppc64_skip_trampoline_code_1` / `ppc64_skip_trampoline_code`: detect a PLT stub, compute the target entry, optionally resolve through solib trampolines, and on ELFv2 skip local/global entrypoint prefixes.
  - `ppc64_convert_from_func_ptr_addr`: converts `.opd` function descriptors into real code addresses by reading section contents and adjusting for relocation bases.
  - `ppc64_elf_make_msymbol_special`: for synthetic dot symbols, copies size from the backing ELF symbol.
- Dependencies: PPC instruction helpers from `ppc-tdep.h`, frame/reg access, ELF/BFD APIs, `find_solib_trampoline_target`, entrypoint skip hook.
- Integration role: shared PPC64 glue used by Linux/PPC64 ABI setup and function-pointer handling.
- Risks:
  - PLT recognition is pattern-driven and highly version/assembler/linker specific.
  - Reverse execution relies on ABI-specific saved-`r2` stack slots (`40` for ELFv1, `24` for ELFv2).
  - `.opd` conversion assumes section-wide relocation behavior and target sections being present.
- Study notes: the main mental model is “match stub shape -> compute PLT offset -> read descriptor/entry -> optionally skip ELFv2 local-entry prefix”.

## `sources/binutils-gdb/gdb/ppc64-tdep.h`
- Purpose: small declaration surface for PPC64-specific helpers.
- Important symbols/config:
  - `ppc64_skip_trampoline_code`
  - `ppc64_convert_from_func_ptr_addr`
  - `ppc64_elf_make_msymbol_special`
- Dependencies: `gdbarch`, `frame_info_ptr`, `target_ops`, ELF/BFD symbol types.
- Integration role: lets Linux/PPC64 and generic PPC code call into shared 64-bit trampoline and descriptor logic.
- Risks/study notes: this header is intentionally narrow; most PPC64 complexity lives in the `.c` pattern tables and target-resolution helpers.
