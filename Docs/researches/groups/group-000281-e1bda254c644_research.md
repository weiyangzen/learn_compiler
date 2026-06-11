## `sources/binutils-gdb/gdb/arch/loongarch-insn.h`
- Purpose: header-only LoongArch instruction classifier. It mirrors opcode/mask constants from `opcodes/loongarch-opc.c`, generates `is_<insn>_insn(uint32_t)` predicates, then builds higher-level category checks like `is_data_process_insn`, `is_float_insn`, `is_branch_insn`, and atomic/bounds-check groups.
- Important symbols: `OP_*` and `MASK_*` macro tables, `DECLARE_INSN`, and the many aggregate predicates at the end. The design is simple bit-test dispatch: `(insn & mask) == opcode`.
- Dependencies/integration: requires `bool` and `uint32_t` from includers; intended for LoongArch target-dependent decode/classification code inside GDB. It is ABI/tooling-relevant because exact opcode/mask values drive instruction recognition.
- Risks/study notes: this file is large, duplicated data, and manually mirrored from upstream opcode sources, so drift is the main maintenance risk. There are visible alias-style definitions where multiple compare mnemonics share opcodes, and one cosmetic typo-like call site `DECLARE_INSN(screl_d, OP_SCREL_D, MASK_LLACQ_D)` uses the wrong mask name but not obviously the wrong value because both masks are `0xfffffc00` here.

## `sources/binutils-gdb/gdb/arch/loongarch-syscall.h`
- Purpose: exports LoongArch Linux syscall numbers as an enum for debugger-side syscall decoding.
- Important symbols: `enum loongarch_syscall` with Linux generic and LoongArch-specific numbering, including gaps and the terminal `loongarch_sys_syscalls = 463`.
- Dependencies/integration: purely declarative; meant for target-dependent syscall handling or XML/syscall mapping code elsewhere in GDB.
- Risks/study notes: the file explicitly tracks kernel UAPI headers, so version drift is the main risk. Numeric gaps are intentional and should not be “cleaned up”.

## `sources/binutils-gdb/gdb/arch/loongarch.c`
- Purpose: constructs LoongArch target descriptions and, in non-gdbserver builds, caches them by architectural feature set.
- Important symbols: `loongarch_create_target_description`, `loongarch_lookup_target_description`, `loongarch_gdbarch_features_hasher`, and the `loongarch_tdesc_cache` `std::unordered_map`.
- Dependencies/integration: depends on `loongarch.h`, `gdbsupport/tdesc.h`, and generated feature sources `base32.c`, `base64.c`, `fpu.c`, `lsx.c`, `lasx.c`, `lbt.c`. The returned `target_desc` is used to select/create matching `gdbarch` instances.
- Risks/study notes: creation is only partially feature-gated. `xlen` affects base register set and architecture string, but FPU/LSX/LASX/LBT features are always created, and cache correctness depends on `loongarch_gdbarch_features` equality/hash in `loongarch.h`.

## `sources/binutils-gdb/gdb/arch/loongarch.h`
- Purpose: shared LoongArch arch metadata: register numbering, floating-point type enum, LBT sizing, and the feature key used for target-description/gdbarch selection.
- Important symbols: `enum loongarch_regnum`, `enum loongarch_fputype`, `LOONGARCH_LBT_REGS_SIZE`, and `struct loongarch_gdbarch_features`.
- Dependencies/integration: included by both GDB and gdbserver; exposes either `loongarch_create_target_description` or cached `loongarch_lookup_target_description` depending on `GDBSERVER`.
- Risks/study notes: `loongarch_gdbarch_features::operator==` and `hash()` only use `xlen`, ignoring `fputype`. That means distinct feature sets can collide and compare equal, which directly undermines cache correctness and architecture matching.

## `sources/binutils-gdb/gdb/arch/ppc-linux-common.c`
- Purpose: common Linux/PPC feature detection and target-description selection logic.
- Important symbols: `ppc_linux_has_isa205` uses `PPC_FEATURE_HAS_DFP` as a proxy for ISA 2.05-era enlarged FPSCR; `ppc_linux_match_description` selects one prebuilt `target_desc` from feature booleans like `vsx`, `altivec`, `isa205`, `isa207`, `htm`, `ppr_dscr`.
- Dependencies/integration: depends on `ppc-linux-common.h` and `ppc-linux-tdesc.h`, which declares the static generated descriptions. This is the central switchboard that maps runtime-detected PPC features to a concrete tdesc.
- Risks/study notes: the ISA 2.05 test is intentionally heuristic because HWCAP reporting is inconsistent. If future kernels or CPUs decouple higher-FPSCR behavior from DFP, this proxy could misclassify targets.

## `sources/binutils-gdb/gdb/arch/ppc-linux-common.h`
- Purpose: shared PPC/Linux constants for regset sizes plus the small feature struct used to select target descriptions.
- Important symbols: `PPC_LINUX_SIZEOF_*` regset constants, `struct ppc_linux_features`, `ppc_linux_no_features`, and declarations for `ppc_linux_has_isa205` / `ppc_linux_match_description`.
- Dependencies/integration: used by both native/core-note code and tdesc-selection code. The size macros are ABI-relevant because they describe exact note/regset layouts.
- Risks/study notes: the size macros encode multiple kernel/corefile formats and must stay aligned with platform ABIs. `ppc_linux_features` is a simple bag of booleans; any newly relevant capability requires touching both this struct and the selection ladder in `.c`.

## `sources/binutils-gdb/gdb/arch/ppc-linux-tdesc.h`
- Purpose: declares the generated PPC/Linux `target_desc` objects shared across GDB, gdbserver, and IPA.
- Important symbols: the `extern const_target_desc_up tdesc_powerpc_*` declarations for 32/64-bit, Altivec, VSX, ISA 2.05/2.07, HTM, and e500 variants.
- Dependencies/integration: consumed by `ppc_linux_match_description` and any code that needs the canonical prebuilt tdescs.
- Risks/study notes: the names encode feature combinations, so consistency between these declarations and the selector logic is critical. Missing a declared/generated pair would fail at link time, not compile time.

## `sources/binutils-gdb/gdb/arch/riscv.c`
- Purpose: builds RISC-V target descriptions from feature tuples and caches them in non-gdbserver builds.
- Important symbols: `riscv_create_target_description`, `riscv_lookup_target_description`, `riscv_gdbarch_features_hasher`, and `riscv_tdesc_cache`.
- Dependencies/integration: includes generated feature builders for `32bit-cpu`, `64bit-cpu`, `32bit-fpu`, `64bit-fpu`, and `rv32e-xregs`. It sets the architecture string like `riscv:rv32i`, `rv32e`, `rv64i`, optionally suffixed with `f/d/q`.
- Risks/study notes: the architecture string recognizes RV128 and `flen==16`, but feature creation only handles `xlen` 4/8 and `flen` 4/8. Vector creation is explicitly unsupported for locally constructed native tdescs and raises `error()` if `vlen != 0`.

## `sources/binutils-gdb/gdb/arch/riscv.h`
- Purpose: defines the feature key used to distinguish RISC-V gdbarch/tdesc configurations.
- Important symbols: `struct riscv_gdbarch_features` with `xlen`, `flen`, `vlen`, `embedded`, and register-presence booleans for `fcsr`, `fflags`, and `frm`; plus equality/hash operators.
- Dependencies/integration: used by both GDB and gdbserver; the fields are richer than LoongArch’s and match the cache key used in `riscv.c`.
- Risks/study notes: hash/equality cover all visible fields, which is good, but any future field added here must be included in both operators. The comments document valid ranges more fully than the creator currently supports.

## `sources/binutils-gdb/gdb/arch/tic6x.c`
- Purpose: creates TI C6x target descriptions based on a coarse feature enum.
- Important symbols: `tic6x_create_target_description` and the feature ladder `C6X_CORE`, `C6X_GP`, `C6X_C6XP`.
- Dependencies/integration: pulls in generated feature fragments `tic6x-core.c`, `tic6x-gp.c`, `tic6x-c6xp.c`, and sets both architecture (`"tic6x"`) and OS ABI (`GDB_OSABI_LINUX`).
- Risks/study notes: this is intentionally small and deterministic; the main maintenance point is that feature ordering controls register numbering. There is no cache layer here.

## `sources/binutils-gdb/gdb/arch/tic6x.h`
- Purpose: declares the C6x feature enum and tdesc factory.
- Important symbols: `enum c6x_feature` and `tic6x_create_target_description`.
- Dependencies/integration: thin public interface for the implementation in `tic6x.c`.
- Risks/study notes: `C6X_LAST` is present, suggesting enum-range iteration elsewhere, but no such use is visible here.

## `sources/binutils-gdb/gdb/arch/x86-linux-tdesc-features.c`
- Purpose: centralizes which XSAVE/XSTATE bits matter for Linux x86 target-description creation, and converts between bitmaps and compact cache/IPC indices.
- Important symbols: `struct x86_xstate_feature`, `x86_linux_all_xstate_features[]`, the three `*_xstate_bv_feature_mask_*` constexpr builders, `x86_linux_xstate_bv_to_tdesc_idx` under `GDBSERVER`, and `x86_linux_tdesc_idx_to_xstate_bv` / `*_tdesc_count` under `IN_PROCESS_AGENT`.
- Dependencies/integration: depends on feature-bit constants from `x86-xstate.h`. It sits between Linux register-feature discovery and the tdesc caches/gdbserver-to-IPA protocol.
- Risks/study notes: table order is semantically important because it defines bit positions in the generated index; changing order is effectively a wire-format change for gdbserver/IPA coordination. The table also encodes per-ABI filtering, so adding new xstate features requires updating both masks and index mapping logic.

## `sources/binutils-gdb/gdb/arch/x86-linux-tdesc-features.h`
- Purpose: public interface for x86/Linux xstate-feature masking and index conversion helpers.
- Important symbols: declarations for `x86_linux_{amd64,x32,i386}_xstate_bv_feature_mask`, plus conditional `x86_linux_xstate_bv_to_tdesc_idx`, `*_tdesc_count`, and `x86_linux_tdesc_idx_to_xstate_bv`.
- Dependencies/integration: used by both gdbserver and in-process agent builds; gated APIs reflect which side needs which direction of conversion.
- Risks/study notes: comments clarify that the bitmap includes both user and supervisor components. Any mismatch between `GDBSERVER` and `IN_PROCESS_AGENT` builds would break index round-tripping.

## `sources/binutils-gdb/gdb/arch/x86-linux-tdesc.h`
- Purpose: declares the post-initialization hook for newly created x86/Linux target descriptions.
- Important symbols: `x86_linux_post_init_tdesc(target_desc *tdesc, bool is_64bit)`.
- Dependencies/integration: called by i386/amd64 Linux description readers after tdesc creation, but not when a cached tdesc is reused.
- Risks/study notes: this is just an interface contract; the comment makes the cache behavior important because post-init is skipped on cache hits.

## `sources/binutils-gdb/gdb/arch/xtensa.h`
- Purpose: defines the Xtensa ELF core-file general-register layout as seen in `.reg`.
- Important symbols: `xtensa_elf_greg_t`, `xtensa_elf_gregset_t`, `XTENSA_ELF_NGREG`, and `C0_NREGS`.
- Dependencies/integration: ABI-facing structure copied from target-side ELF headers; used by corefile/register-set code.
- Risks/study notes: the layout is explicit, including many reserved words and `ar[64]`. Any kernel/ELF layout drift would require synchronized updates because this structure fixes field order and count.

## `sources/binutils-gdb/gdb/arm-bsd-tdep.c`
- Purpose: BSD/ARM core-file regset support for `.reg` and `.reg2` sections.
- Important symbols: `ARMBSD_SIZEOF_GREGS`, `ARMBSD_SIZEOF_FPREGS`, `armbsd_supply_gregset`, `armbsd_supply_fpregset`, and `armbsd_iterate_over_regset_sections`.
- Dependencies/integration: depends on `regcache`, `regset`, and ARM register numbering from `arm-tdep.h`. It wires register-note sections into GDB’s generic corefile iteration callback.
- Risks/study notes: supply-only regsets imply this path is for reading cores, not writing them. `armbsd_supply_gregset` also recognizes concatenated FP data following GPRs in `.reg`, so section-size handling matters.

## `sources/binutils-gdb/gdb/arm-fbsd-nat.c`
- Purpose: FreeBSD/ARM native target backend for ptrace register access and target-description discovery.
- Important symbols: `arm_fbsd_nat_target` overrides `fetch_registers`, `store_registers`, and `read_description`; `INIT_GDB_FILE` registers the target.
- Dependencies/integration: uses generic FreeBSD helpers (`fbsd_nat_target`, `fetch_register_set`, `fetch_regset`), ARM regset definitions from `arm-fbsd-tdep.h`, and optional ptrace features `PT_GETVFPREGS` / `PT_GETREGSET`.
- Risks/study notes: TLS support is conditional on both kernel support and `tdep->tls_regnum > 0`. `read_description` falls back to the underlying target if there is no inferior or auxv/TLS probing cannot identify a FreeBSD-specific description.

## `sources/binutils-gdb/gdb/arm-fbsd-tdep.c`
- Purpose: FreeBSD/ARM ABI glue: regset mappings, sigtramp unwinding, auxv-based tdesc selection, TLS address resolution, and OS ABI registration.
- Important symbols: `arm_fbsd_gregmap`, `arm_fbsd_vfpregmap`, `arm_fbsd_tls_regmap`, `arm_fbsd_sigframe`, `arm_fbsd_*_regset`, `arm_fbsd_read_description_auxv`, `arm_fbsd_get_thread_local_address`, and `arm_fbsd_init_abi`.
- Dependencies/integration: depends on ARM/AArch32 tdep code, FreeBSD ABI helpers, auxv parsing, tramp-frame machinery, and solib SVR4 helpers. It installs regset-section iteration, core-description reading, sigframe unwinder, TLS hooks, and software single-step.
- Risks/study notes: signal-frame offsets and structure comments are tightly coupled to FreeBSD kernel/user ABI layouts. The code explicitly avoids `.reg2` VFP notes because FreeBSD cores contain zero-filled FP data there, using `.reg-arm-vfp` instead.

## `sources/binutils-gdb/gdb/arm-fbsd-tdep.h`
- Purpose: shared constants and declarations for FreeBSD/ARM target support.
- Important symbols: `ARM_FBSD_SIZEOF_*` regset constants, `HWCAP_*` bit definitions, `arm_fbsd_{g,vfp,tls}regset`, and the two overloads of `arm_fbsd_read_description_auxv`.
- Dependencies/integration: supports both native and corefile paths in the matching `.c` files.
- Risks/study notes: the HWCAP constants and regset sizes are ABI facts; wrong values would mis-detect features or mis-parse notes. The overload split separates “current inferior” lookup from explicit auxv/target-driven lookup.

## `sources/binutils-gdb/gdb/arm-linux-nat.c`
- Purpose: Linux/ARM native backend for ptrace register transfer, target-description detection, TLS support for `libthread_db`, and hardware breakpoint/watchpoint management.
- Important symbols: `arm_linux_nat_target`, the register helpers `fetch_regs/fpregs/wmmx_regs/vfp_regs` and `store_*`, `ps_get_thread_area`, `read_description`, hardware-breakpoint capability/state structs, and the per-thread/process caches used by `low_*` hooks.
- Dependencies/integration: depends on Linux ptrace interfaces, `linux_nat_target`, ARM/Linux tdep helpers, AArch32 regcache helpers, auxv/HWCAP detection, and thread/LWP management. It is the runtime/native half paired with `arm-linux-tdep.c`.
- Risks/study notes: hardware breakpoint capability is cached in a static singleton from the first successful probe, which can become a hidden assumption if multiple inferiors or environments differ. The watchpoint path enforces kernel interface limits (power-of-two lengths, bounded by `max_wp_length`) and includes a specific workaround for `PTRACE_SETHBPREGS` address/control validation ordering.

## `sources/binutils-gdb/gdb/arm-linux-tdep.c`
- Purpose: the main Linux/ARM target-dependent implementation: breakpoint encodings, signal tramp unwinding, corefile regset support, syscall decoding, software/displaced single-step, SystemTap operand parsing, and process-record syscall metadata.
- Important symbols: breakpoint byte arrays for ARM/Thumb/Thumb2 and EABI/OABI, sigreturn/restart trampoline descriptors, `arm_linux_supply_*` / `collect_*` regset handlers, `arm_linux_get_syscall_number`, `arm_linux_software_single_step`, `arm_linux_displaced_step_copy_insn`, `arm_canonicalize_syscall`, `arm_linux_syscall_record`, and `arm_linux_init_abi`.
- Dependencies/integration: pulls together a large slice of GDB infrastructure: tramp frames, regsets, solib handling, auxv, syscall XML, process record, SystemTap parsing, displaced stepping, and ARM instruction-flow helpers. It installs many `gdbarch` methods during OS ABI init.
- Risks/study notes: this file contains many hardcoded kernel/libc/ABI constants and layout assumptions, so drift risk is high. OABI/EABI, ARM/Thumb/Thumb2, old/new signal-frame forms, and kernel-helper/displaced-step cases are all handled separately, making this a high-complexity maintenance hotspot.

## `sources/binutils-gdb/gdb/arm-linux-tdep.h`
- Purpose: shared ARM/Linux register-format constants and helper declarations, especially for NWFPE/FPA emulation.
- Important symbols: `ARM_LINUX_SIZEOF_NWFPE`, `NWFPE_*_OFFSET`, the `arm_linux_supply/collect_*` declarations, and Linux ARM `HWCAP_*` values.
- Dependencies/integration: consumed by both native register-transfer code and target-dependent regset/corefile code.
- Risks/study notes: the NWFPE layout comments explain why register conversion code has to respect per-register tags. These constants are low-level ABI definitions; incorrect offsets would silently corrupt FP register interpretation.
