## `sources/bpf-next/tools/arch/arm64/include/asm/cputype.h`
- Purpose: arm64 CPU identification/selection header for tools-side code. It defines MPIDR/MIDR bit layouts, implementor/part constants, and ready-made MIDR model IDs used to recognize cores and errata-relevant revisions.
- Important symbols and deps: `MPIDR_AFFINITY_LEVEL`, `MIDR_*` extractors, `MIDR_CPU_MODEL`, `MIDR_RANGE`/`struct midr_range`, `read_cpuid_*()` helpers, and `cpu_errata_set_target_impl()`. Non-assembler code depends on [`asm/sysreg.h`](sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h).
- Integration/risk/study notes: this is central to CPU-model matching and errata gating; correctness depends on exact architectural bit encodings. The Qualcomm notes show aliasing/rebranding risk where marketed cores do not map 1:1 to unique MIDRs.

## `sources/bpf-next/tools/arch/arm64/include/asm/esr.h`
- Purpose: defines arm64 ESR/exception syndrome class and ISS/ISS2 decoding constants for traps, aborts, sysreg accesses, MOPS/SME, breakpoints, and related exception metadata.
- Important symbols and deps: `ESR_ELx_EC_*`, `ESR_ELx_ISS*`, fault-status helpers, `esr_sys64_to_sysreg()`, `esr_cp15_to_sysreg()`, and inline classifiers like `esr_is_data_abort()` and `esr_fsc_is_translation_fault()`. It depends on [`asm/sysreg.h`](sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h) and non-assembler types.
- Integration/risk/study notes: this header is ABI-critical for trap decoding in tooling and virtualization paths. Risk is mainly silent misdecode when new architectural classes arrive or when callers confuse ISS vs ISS2 handling.

## `sources/bpf-next/tools/arch/arm64/include/asm/gpr-num.h`
- Purpose: maps arm64 register names (`x0`..`x30`, `w0`..`w30`, `xzr`, `wzr`) to numeric register IDs for assembler macros and inline-asm string generation.
- Important symbols and deps: assembler emits `.equ .L__gpr_num_*`; C-side uses the string macro block `__DEFINE_ASM_GPR_NUMS`. It is consumed by [`asm/sysreg.h`](sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h) to synthesize `mrs_s`/`msr_s`.
- Integration/risk/study notes: tiny but foundational for unsupported/sysreg-encoded instructions. Risk is low, but any naming mismatch breaks macro-expanded assembly rather than type-checked C.

## `sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h`
- Purpose: the main arm64 system-register and system-instruction encoding layer for tools code, covering raw encodings, named sysregs, read/write helpers, barriers, TLBI/AT opcodes, SCTLR/MAIR field constants, and related architectural bitfields.
- Important symbols and deps: `sys_reg()`, `__emit_inst`, `read_sysreg[_s]`, `write_sysreg[_s]`, `sysreg_clear_set[_s]`, `read_sysreg_par()`, many `SYS_*` register encodings, and large feature/bit definitions. It depends on Linux bit helpers, KASAN tag constants, [`asm/gpr-num.h`](sources/bpf-next/tools/arch/arm64/include/asm/gpr-num.h), `asm/alternative.h`, and generated `"asm/sysreg-defs.h"`.
- Integration/risk/study notes: this is a core binary-tooling header; generated and handwritten encodings coexist, so generation consistency matters. Risks are assembler-version compatibility, config-conditioned instruction emission (`CONFIG_BROKEN_GAS_INST`, endianness), and subtle architectural side effects from direct sysreg access macros.

## `sources/bpf-next/tools/arch/arm64/include/uapi/asm/bitsperlong.h`
- Purpose: fixes arm64 userspace word size for tools headers by setting `__BITS_PER_LONG` to `64`.
- Important symbols and deps: only `__BITS_PER_LONG`, then inclusion of `asm-generic/bitsperlong.h`.
- Integration/risk/study notes: trivial ABI shim; any divergence would corrupt structure/layout assumptions in imported UAPI code.

## `sources/bpf-next/tools/arch/arm64/include/uapi/asm/kvm.h`
- Purpose: arm64 KVM UAPI mirror for tools/userspace, defining vCPU register layouts, target IDs, device groups, register-ID encoding, timer/fw pseudo-registers, SVE register numbering, VGIC control constants, PMU filters, PSCI exposure, and SMCCC filtering structures.
- Important symbols and deps: `struct kvm_regs`, `struct kvm_vcpu_init`, `ARM64_SYS_REG(...)`, `KVM_REG_ARM_*`, `KVM_REG_ARM64_SVE_*`, VGIC constants, `struct kvm_vcpu_events`, `struct kvm_smccc_filter`, and feature-ID mask-range structures. It depends on Linux types plus arm64 ptrace/SVE context definitions.
- Integration/risk/study notes: this is ABI surface, so enum/order/value stability is critical. The comment on swapped virtual-timer register definitions is especially important: callers must use these exact macros, not recomputed encodings.

## `sources/bpf-next/tools/arch/arm64/include/uapi/asm/mman.h`
- Purpose: tools-side arm64 mmap header shim for perf.
- Important symbols and deps: includes `uapi/asm-generic/mman.h` and force-defines `MAP_32BIT` as `0` because arm64 does not provide it.
- Integration/risk/study notes: compatibility convenience only; the zero-value fallback means code can compile portably without implying actual `MAP_32BIT` behavior.

## `sources/bpf-next/tools/arch/arm64/include/uapi/asm/perf_regs.h`
- Purpose: defines perf register indices for arm64 sampled register capture.
- Important symbols and deps: `enum perf_event_arm_regs`, `PERF_REG_ARM64_MAX`, pseudo-register `PERF_REG_ARM64_VG`, and `PERF_REG_EXTENDED_MASK`.
- Integration/risk/study notes: enum ordering is an ABI contract with perf tooling and unwind/sample consumers. The jump to `VG = 46` leaves a sparse extended namespace that consumers must not assume is contiguous.

## `sources/bpf-next/tools/arch/arm64/include/uapi/asm/unistd.h`
- Purpose: arm64 syscall-feature selection header for tools builds.
- Important symbols and deps: `__ARCH_WANT_*` feature toggles, then inclusion of `asm-generic/unistd.h`.
- Integration/risk/study notes: mostly declarative; it shapes which generic syscall definitions are exposed rather than defining numbers locally.

## `sources/bpf-next/tools/arch/arm64/tools/Makefile`
- Purpose: generates the arm64 tools header `asm/sysreg-defs.h` from an AWK script and a sysreg table.
- Important symbols and deps: `arm64_gen_sysreg`, `arm64_sysreg_tbl`, `arm64_generated_dir`, `arm64_sysreg_defs`; includes `tools/scripts/Makefile.include`.
- Integration/risk/study notes: build-time generation is part of the contract for [`asm/sysreg.h`](sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h). Risk is stale generated output or broken relative-path computation if `top_srcdir`/`OUTPUT` handling changes.

## `sources/bpf-next/tools/arch/csky/include/uapi/asm/perf_regs.h`
- Purpose: perf register index enumeration for C-SKY.
- Important symbols and deps: `enum perf_event_csky_regs`, with ABI-dependent extra registers behind `__CSKYABIV2__`.
- Integration/risk/study notes: register numbering changes with ABI variant, so producers/consumers must compile against matching ABI settings.

## `sources/bpf-next/tools/arch/hexagon/include/uapi/asm/mman.h`
- Purpose: Hexagon mmap compatibility shim for tools/perf.
- Important symbols and deps: includes generic mman header and defines missing `MAP_32BIT` as `0`.
- Integration/risk/study notes: compile-time portability aid only; no architectural semantics are implemented.

## `sources/bpf-next/tools/arch/hexagon/include/uapi/asm/unistd.h`
- Purpose: Hexagon syscall feature-selection shim for imported generic `unistd` definitions.
- Important symbols and deps: aliases `sys_mmap2` to `sys_mmap_pgoff`, sets several `__ARCH_WANT_*` toggles, then includes `asm-generic/unistd.h`.
- Integration/risk/study notes: comments explain multiple kernel inclusion modes, so this file must stay macro-safe. It is declarative but ABI-sensitive.

## `sources/bpf-next/tools/arch/loongarch/include/asm/inst.h`
- Purpose: LoongArch instruction-format and emitter header for binary patching/assembly generation in tools.
- Important symbols and deps: opcode enums, packed bitfield structs for multiple encoding formats, `union loongarch_instruction`, GPR enum, and `DEF_EMIT_REG2I16_FORMAT` generating `emit_jirl()`.
- Integration/risk/study notes: bitfield layout is compiler- and endianness-sensitive territory, though this style mirrors kernel practice. The file currently exposes only a small emitter subset, so callers need exact format knowledge for anything else.

## `sources/bpf-next/tools/arch/loongarch/include/asm/orc_types.h`
- Purpose: LoongArch ORC unwinder type definitions for stack-unwind metadata.
- Important symbols and deps: ORC base-register/type constants and `struct orc_entry` carrying stack/frame/return-address offsets, base regs, type, and signal flag.
- Integration/risk/study notes: unwind metadata layout is compact and bit-packed; consumers must preserve exact field meanings. Study the comments around `ORC_REG_PREV_SP` because they define the unwinder’s conceptual frame model.

## `sources/bpf-next/tools/arch/loongarch/include/uapi/asm/perf_regs.h`
- Purpose: perf register numbering for LoongArch.
- Important symbols and deps: `enum perf_event_loongarch_regs` for `PC` and `R1`..`R31`.
- Integration/risk/study notes: intentionally skips `R0` as an exposed perf register, reflecting architecture-specific ABI expectations.

## `sources/bpf-next/tools/arch/loongarch/include/uapi/asm/unistd.h`
- Purpose: minimal LoongArch syscall feature-selection header.
- Important symbols and deps: sets `__ARCH_WANT_SYS_CLONE`, then includes `asm-generic/unistd.h`.
- Integration/risk/study notes: very small surface; behavior is inherited almost entirely from generic syscall definitions.

## `sources/bpf-next/tools/arch/microblaze/include/uapi/asm/mman.h`
- Purpose: MicroBlaze mmap compatibility shim for tools/perf.
- Important symbols and deps: includes generic mman and defines `MAP_32BIT` as `0`.
- Integration/risk/study notes: same portability pattern as other arches; zero means “unsupported but compilable”.

## `sources/bpf-next/tools/arch/mips/include/asm/barrier.h`
- Purpose: MIPS tools-side full memory barrier definitions.
- Important symbols and deps: `mb()`, `rmb()`, `wmb()` all expand to a `sync` sequence bracketed by `.set mips2`/`.set mips0`.
- Integration/risk/study notes: comment explicitly says this is an approximation copied from perf-side code, not a full kernel-faithful port. That is the main risk for subtle memory-ordering or config-specific behavior.

## `sources/bpf-next/tools/arch/mips/include/asm/errno.h`
- Purpose: non-UAPI wrapper around MIPS errno definitions with a local max-error marker.
- Important symbols and deps: includes `uapi/asm/errno.h` and defines `EMAXERRNO 1133`.
- Integration/risk/study notes: tiny glue layer; `EMAXERRNO` tracks the highest defined errno value and depends on the UAPI file staying aligned.

## `sources/bpf-next/tools/arch/mips/include/uapi/asm/bitsperlong.h`
- Purpose: publishes MIPS word size via `_MIPS_SZLONG`.
- Important symbols and deps: `__BITS_PER_LONG _MIPS_SZLONG`, then `asm-generic/bitsperlong.h`.
- Integration/risk/study notes: structure layout correctness depends on `_MIPS_SZLONG` being provided consistently by the toolchain.

## `sources/bpf-next/tools/arch/mips/include/uapi/asm/errno.h`
- Purpose: MIPS-specific errno numbering table matching MIPS ABI conventions.
- Important symbols and deps: large set of explicit errno values and aliases such as `EWOULDBLOCK`, `EFSCORRUPTED`, and high-valued `EDQUOT 1133`.
- Integration/risk/study notes: this is ABI data, not logic. The sparse/high numbering means code must not assume Linux errno ranges are compact or uniform across architectures.

## `sources/bpf-next/tools/arch/mips/include/uapi/asm/kvm.h`
- Purpose: MIPS KVM UAPI definitions for vCPU regs, CP0/KVM/FPU register-ID encoding, timer control registers, and debug/interrupt structures.
- Important symbols and deps: `struct kvm_regs`, `KVM_REG_MIPS_*` namespaces, `KVM_REG_MIPS_COUNT_*`, FPU/MSA register macros, `struct kvm_debug_exit_arch`, `struct kvm_mips_interrupt`.
- Integration/risk/study notes: one-reg ID layout is heavily bit-encoded; userspace must follow the documented split by register set/subset. Timer freeze/resume semantics in `COUNT_CTL` are stateful and easy to misuse.

## `sources/bpf-next/tools/arch/mips/include/uapi/asm/mman.h`
- Purpose: standalone MIPS memory-mapping/protection constant table for tools/perf, including fixes for missing advices/flags.
- Important symbols and deps: explicit `MADV_*`, `MAP_*`, and `PROT_*` values, plus zeroed compatibility definitions for `MADV_SOFT_OFFLINE`, `MAP_32BIT`, `MAP_UNINITIALIZED`.
- Integration/risk/study notes: unlike most other arch shims, this does not include the generic header and instead spells out constants. That makes drift risk higher if kernel UAPI values change.

## `sources/bpf-next/tools/arch/mips/include/uapi/asm/perf_regs.h`
- Purpose: perf register numbering for MIPS.
- Important symbols and deps: `enum perf_event_mips_regs` for `PC` and `R1`..`R31`, with `PERF_REG_MIPS_MAX`.
- Integration/risk/study notes: straight ABI enum; no helper macros beyond the max marker.

## `sources/bpf-next/tools/arch/parisc/include/uapi/asm/bitsperlong.h`
- Purpose: parisc word-size selection header for 32-bit vs 64-bit userspace.
- Important symbols and deps: `__BITS_PER_LONG` and `SHIFT_PER_LONG` keyed on `__LP64__`, then generic bitsperlong include.
- Integration/risk/study notes: `SHIFT_PER_LONG` is additional arch metadata some generic bit operations may rely on.

## `sources/bpf-next/tools/arch/parisc/include/uapi/asm/errno.h`
- Purpose: parisc-specific errno numbering table, mixing HP-UX-compatible values with Linux-only extensions.
- Important symbols and deps: explicit errno values, aliases like `ECANCELLED`/`ECANCELED`, `EDEADLOCK`, `EFSCORRUPTED`.
- Integration/risk/study notes: comment clearly separates HP-UX-inherited numbering from Linux additions; compatibility consumers should not assume generic Linux errno values.

## `sources/bpf-next/tools/arch/parisc/include/uapi/asm/mman.h`
- Purpose: parisc memory-mapping constant shim for tools/perf.
- Important symbols and deps: explicit `MADV_*`, `MAP_*`, `PROT_*` values and compatibility zeroes for `MAP_32BIT`/`MAP_UNINITIALIZED`.
- Integration/risk/study notes: like MIPS, values are locally duplicated rather than imported from generic headers, which increases maintenance drift risk.

## `sources/bpf-next/tools/arch/powerpc/include/asm/barrier.h`
- Purpose: powerpc memory-ordering primitives for tools code.
- Important symbols and deps: full barriers `mb/rmb/wmb` via `sync`; on `__powerpc64__`, also `smp_lwsync`, `smp_store_release`, `smp_load_acquire`.
- Integration/risk/study notes: comments document why only `sync` satisfies non-SMP/device ordering. The 64-bit-only acquire/release helpers mean behavior is intentionally narrower on 32-bit builds.

## `sources/bpf-next/tools/arch/powerpc/include/uapi/asm/bitsperlong.h`
- Purpose: exposes powerpc user word size based on `__powerpc64__`.
- Important symbols and deps: `__BITS_PER_LONG` and generic bitsperlong inclusion.
- Integration/risk/study notes: trivial but ABI-relevant for imported UAPI structures.

## `sources/bpf-next/tools/arch/powerpc/include/uapi/asm/errno.h`
- Purpose: powerpc errno wrapper with one overridden alias/value.
- Important symbols and deps: includes generic errno, undefines and redefines `EDEADLOCK` to `58`.
- Integration/risk/study notes: this is a small compatibility override; consumers must not assume `EDEADLOCK == EDEADLK`.

## `sources/bpf-next/tools/arch/powerpc/include/uapi/asm/kvm.h`
- Purpose: extensive powerpc KVM UAPI mirror covering register sets, `kvm_sregs` variants, debug state, one-reg IDs, device groups (XICS/XIVE/MPIC), TCE/RMA/HTAB/MMU structures, and many PPC-specific capabilities.
- Important symbols and deps: `struct kvm_regs`, `struct kvm_sregs`, `KVM_SREGS_E_*` feature bits, many `KVM_REG_PPC_*` one-reg IDs including TM state, interrupt controller device groups, and MMU/CPU-characterization structs.
- Integration/risk/study notes: this is a large ABI header with multiple historical layers. The `kvm_sregs` union and feature-bit gating are the key study points because they control which subfields are valid and writable.

## `sources/bpf-next/tools/arch/powerpc/include/uapi/asm/mman.h`
- Purpose: powerpc mmap constant shim layered on top of generic common mman definitions.
- Important symbols and deps: defines a few arch-specific `MAP_*` bits, includes `uapi/asm-generic/mman-common.h`, and defines missing `MAP_32BIT` as `0`.
- Integration/risk/study notes: simpler than the MIPS/parisc local tables because it reuses generic common definitions.

## `sources/bpf-next/tools/arch/powerpc/include/uapi/asm/perf_regs.h`
- Purpose: perf register numbering for powerpc, including PMU-related extended registers.
- Important symbols and deps: `enum perf_event_powerpc_regs`, `PERF_REG_PMU_MASK`, and architecture-generation-specific extended masks `PERF_REG_PMU_MASK_300` and `_31`.
- Integration/risk/study notes: there are two maxima: `PERF_REG_POWERPC_MAX` and `PERF_REG_EXTENDED_MAX`. Consumers need to handle both baseline interrupt-frame regs and optional PMU SPR capture.

## `sources/bpf-next/tools/arch/riscv/include/asm/barrier.h`
- Purpose: RISC-V memory and SMP barrier helpers built on the generic fence encoding macro layer.
- Important symbols and deps: `mb/rmb/wmb`, `smp_mb/rmb/wmb`, and acquire/release helpers using `RISCV_FENCE(...)`. Depends on [`asm/fence.h`](sources/bpf-next/tools/arch/riscv/include/asm/fence.h) and `linux/compiler.h`.
- Integration/risk/study notes: the file explicitly distinguishes device+memory ordering from memory-only ordering, which is the main thing to preserve when porting callers.

## `sources/bpf-next/tools/arch/riscv/include/asm/csr.h`
- Purpose: large RISC-V CSR/constants header for status bits, SATP/HGATP layouts, interrupt/exception causes, CSR numbers, AIA/H extension state, and inline CSR accessors.
- Important symbols and deps: many `SR_*`, `SATP_*`, `CAUSE_*`, `IRQ_*`, `CSR_*` constants plus `csr_read/write/set/clear/swap` helpers. Behavior is heavily conditioned on `CONFIG_64BIT` and `CONFIG_RISCV_M_MODE`.
- Integration/risk/study notes: this is the core architectural register contract for RISC-V tools code. The same symbolic helpers retarget supervisor vs machine mode depending on config, so consumers must understand which privilege model the build selected.

## `sources/bpf-next/tools/arch/riscv/include/asm/fence.h`
- Purpose: minimal assembly-string wrapper for emitting RISC-V `fence` instructions.
- Important symbols and deps: `RISCV_FENCE_ASM(p, s)` and statement-expression `RISCV_FENCE(p, s)`.
- Integration/risk/study notes: tiny helper, but it is the abstraction all higher-level barrier macros depend on.

## `sources/bpf-next/tools/arch/riscv/include/asm/vdso/processor.h`
- Purpose: provides `cpu_relax()` for RISC-V vDSO/userspace-style spin loops.
- Important symbols and deps: under `__riscv_muldiv` it issues a dummy divide to create latency, then uses `pause` or raw `.4byte 0x100000F` depending on `CONFIG_TOOLCHAIN_HAS_ZIHINTPAUSE`, followed by `barrier()`.
- Integration/risk/study notes: implementation is intentionally low-level and toolchain-sensitive. The raw instruction encoding fallback avoids assembler support requirements but is harder to audit.

## `sources/bpf-next/tools/arch/riscv/include/uapi/asm/bitsperlong.h`
- Purpose: defines RISC-V word size from pointer size.
- Important symbols and deps: `__BITS_PER_LONG (__SIZEOF_POINTER__ * 8)` with generic include.
- Integration/risk/study notes: simpler than config-macro-based variants; correctness relies on toolchain pointer model.

## `sources/bpf-next/tools/arch/riscv/include/uapi/asm/perf_regs.h`
- Purpose: perf register numbering for RISC-V integer register state.
- Important symbols and deps: `enum perf_event_riscv_regs` for `PC`, ABI names (`RA`, `SP`, `A*`, `S*`, `T*`), and `PERF_REG_RISCV_MAX`.
- Integration/risk/study notes: pure ABI enum; names track the standard RISC-V calling convention rather than raw `xN` numbering.

## `sources/bpf-next/tools/arch/riscv/include/uapi/asm/unistd.h`
- Purpose: RISC-V syscall feature-selection plus arch-specific icache flush syscall exposure.
- Important symbols and deps: optional `__ARCH_WANT_*` under `__LP64__`, inclusion of `asm-generic/unistd.h`, and explicit definition/declaration of `__NR_riscv_flush_icache`.
- Integration/risk/study notes: the long comment explains why `fence.i` alone is insufficient under Linux scheduling; that syscall rationale is the main study point.

## `sources/bpf-next/tools/arch/s390/include/asm/barrier.h`
- Purpose: s390 tools-side barrier primitives.
- Important symbols and deps: `__ASM_BARRIER` differs by `CONFIG_HAVE_MARCH_Z196_FEATURES`; `mb/rmb/wmb` all use it. Acquire/release helpers are compiler barriers around `READ_ONCE`/`WRITE_ONCE`.
- Integration/risk/study notes: unlike some arches, SMP acquire/release here are not CPU-fence instructions. The distinction between device-ordering barrier and compiler-only acquire/release is important.

## `sources/bpf-next/tools/arch/s390/include/uapi/asm/bitsperlong.h`
- Purpose: fixes s390 userspace word size at 64 bits.
- Important symbols and deps: `__BITS_PER_LONG 64` plus generic include.
- Integration/risk/study notes: trivial ABI shim.

## `sources/bpf-next/tools/arch/s390/include/uapi/asm/kvm.h`
- Purpose: very large s390 KVM UAPI surface, covering storage keys/CMMA, memory operations, interrupt injection/state, protected virtualization commands/info, zpci operations, VM attributes, CPU model feature blocks, register sets, sync-regs layout, and one-reg IDs.
- Important symbols and deps: `struct kvm_s390_mem_op`, `struct kvm_s390_irq`, PV structs (`kvm_pv_cmd`, `kvm_s390_pv_*`), VM CPU model/feature structs, `struct kvm_sync_regs`, and `KVM_REG_S390_*` IDs.
- Integration/risk/study notes: this header mixes classic virtualization, migration, crypto, and UV/protected-guest state. The many unions and reserved areas indicate a forward-compatible ABI that callers must zero/fill carefully.

## `sources/bpf-next/tools/arch/s390/include/uapi/asm/mman.h`
- Purpose: s390 mmap compatibility shim for tools/perf.
- Important symbols and deps: includes generic mman and defines missing `MAP_32BIT` as `0`.
- Integration/risk/study notes: simple portability header.

## `sources/bpf-next/tools/arch/s390/include/uapi/asm/perf_regs.h`
- Purpose: perf register numbering for s390 GPR/FPR/PSW state.
- Important symbols and deps: `enum perf_event_s390_regs` exposes `R0`..`R15`, `FP0`..`FP15`, `MASK`, `PC`.
- Integration/risk/study notes: enum order defines capture ABI; unlike some arches it includes both integer and floating-point registers in the base set.

## `sources/bpf-next/tools/arch/s390/include/uapi/asm/sie.h`
- Purpose: string/code tables and intercept-decode helpers for s390 SIE/diagnose/SIGP/program-interrupt analysis.
- Important symbols and deps: macro-expanded tables like `diagnose_codes`, `sigp_order_codes`, `icpt_prog_codes`, `icpt_insn_codes`, `sie_intercept_code`, plus `icpt_insn_decoder(insn)`.
- Integration/risk/study notes: this is more diagnostic metadata than executable logic. The decoder is intentionally macro-only/simple so userspace parsers can consume it without understanding C control flow.

## `sources/bpf-next/tools/arch/sh/include/asm/barrier.h`
- Purpose: SH barrier definitions with SH4A-specific full barriers and generic fallback.
- Important symbols and deps: for `__SH4A__`, `mb/rmb/wmb` are `synco`; otherwise it includes `asm-generic/barrier.h`.
- Integration/risk/study notes: comments discuss control-register synchronization context, but the exported macros here are only the generic memory barriers.

## `sources/bpf-next/tools/arch/sh/include/uapi/asm/mman.h`
- Purpose: SH mmap compatibility shim for tools/perf.
- Important symbols and deps: includes generic mman and defines `MAP_32BIT 0`.
- Integration/risk/study notes: same portability role as other small `mman.h` fixups.

## `sources/bpf-next/tools/arch/sparc/include/asm/barrier.h`
- Purpose: dispatch header selecting 32-bit or 64-bit sparc barrier implementation.
- Important symbols and deps: compile-time include of `barrier_64.h` for `__sparc__ && __arch64__`, otherwise `barrier_32.h`.
- Integration/risk/study notes: no barrier logic here; architecture-mode selection is the whole job.

## `sources/bpf-next/tools/arch/sparc/include/asm/barrier_32.h`
- Purpose: 32-bit sparc barrier wrapper.
- Important symbols and deps: just includes `asm-generic/barrier.h`.
- Integration/risk/study notes: intentionally minimal; 32-bit sparc tools code accepts generic barriers.

## `sources/bpf-next/tools/arch/sparc/include/asm/barrier_64.h`
- Purpose: 64-bit sparc barrier implementation with an explicit workaround for Spitfire erratum #51.
- Important symbols and deps: `membar_safe(type)` emits a predicted-taken branch with `membar` in the delay slot; `mb` uses `#StoreLoad`, while `rmb/wmb` are compiler barriers; acquire/release helpers use `barrier()`.
- Integration/risk/study notes: the long comment is essential: the strange branch-wrapped membar is deliberate hardware-erratum mitigation, not stylistic assembly.

## `sources/bpf-next/tools/arch/sparc/include/uapi/asm/bitsperlong.h`
- Purpose: sparc word-size selection header.
- Important symbols and deps: `__BITS_PER_LONG` chosen by `__sparc__ && __arch64__`, then generic include.
- Integration/risk/study notes: include guard name mentions alpha, which looks copied, but visible behavior is still straightforward.

## `sources/bpf-next/tools/arch/sparc/include/uapi/asm/errno.h`
- Purpose: sparc/SunOS-compatible errno numbering table.
- Important symbols and deps: explicit values for networking/stream/filesystem errors, SunOS aliases, and later Linux-only additions such as `EHWPOISON`.
- Integration/risk/study notes: comments make the compatibility target explicit. Consumers must not assume generic errno numerics.

## `sources/bpf-next/tools/arch/sparc/include/uapi/asm/mman.h`
- Purpose: sparc mmap constant shim on top of generic common mman definitions.
- Important symbols and deps: defines sparc `MAP_*` bits, includes `uapi/asm-generic/mman-common.h`, and forces `MAP_32BIT 0`.
- Integration/risk/study notes: moderate duplication only for sparc-specific flag values.

## `sources/bpf-next/tools/arch/x86/dell-uart-backlight-emulator/Makefile`
- Purpose: tiny standalone build/install recipe for the Dell UART backlight emulator test utility.
- Important symbols and deps: pattern rule `%: %.c`, `BINDIR`, appended `CFLAGS += -O2 -Wall`, `install`, and `clean`.
- Integration/risk/study notes: no dependency tracking or extra libs; this is meant as a simple userspace helper build, not an integrated subsystem makefile.

## `sources/bpf-next/tools/arch/x86/dell-uart-backlight-emulator/dell-uart-backlight-emulator.c`
- Purpose: userspace emulator for the Dell AIO serial backlight board protocol, useful for testing the kernel `dell-uart-backlight` driver without hardware.
- Important symbols and deps: global `serial_fd`/`brightness`, `dell_uart_checksum()`, empty `signalhdlr()` used to interrupt blocking `read()`, and `main()` parsing fixed command frames (`0x06`, `0x0b`, `0x0c`, `0x0e`) over a raw 9600-baud serial port using termios.
- Integration/risk/study notes: protocol handling is synchronous and frame-length-driven with minimal recovery beyond first-byte resync. Notable risks are unchecked `strcpy()` into a fixed response buffer (safe only because `version_str` is short here), global state, and a likely bug where restoring TTY settings after a `tcsetattr()` failure jumps to `out_restore` before `saved_tty` is guaranteed meaningful.

## `sources/bpf-next/tools/arch/x86/include/asm/amd/ibs.h`
- Purpose: x86 AMD IBS data-layout header describing MSR-backed fetch/op sample formats and perf transport structure.
- Important symbols and deps: data-source constants, unions `ibs_fetch_ctl`, `ibs_op_ctl`, `ibs_op_data{,2,3}`, `ic_ibs_extd_ctl`, and `struct perf_ibs_data`. It depends on `msr-index.h`.
- Integration/risk/study notes: these are packed bitfield views of hardware MSRs, so exact field widths/order matter. Good study target if tracing how perf decodes IBS raw sample payloads.

## `sources/bpf-next/tools/arch/x86/include/asm/asm.h`
- Purpose: x86 assembler/C dual-use macro layer for instruction formatting, pointer-size/register selection, calling-convention register aliases, and exception-table emission.
- Important symbols and deps: `__ASM_FORM*`, `__ASM_SEL`, `_ASM_*` register/instruction aliases, argument-register macros, and under `__KERNEL__`, `_ASM_EXTABLE*`, `_ASM_NOKPROBE`, and `ASM_CALL_CONSTRAINT`.
- Integration/risk/study notes: this is foundational support for inline asm and assembly sources. Many macros change semantics between 32-bit and 64-bit builds, so callers must understand the selected mode.

## `sources/bpf-next/tools/arch/x86/include/asm/atomic.h`
- Purpose: basic x86 atomic integer and bit-test operations for tools code.
- Important symbols and deps: `atomic_read/set/inc`, `atomic_dec_and_test`, `atomic_cmpxchg`, `test_and_set_bit`, `test_and_clear_bit`. It depends on `rmwcc.h`, [`asm/asm.h`](sources/bpf-next/tools/arch/x86/include/asm/asm.h), and [`asm/cmpxchg.h`](sources/bpf-next/tools/arch/x86/include/asm/cmpxchg.h).
- Integration/risk/study notes: the implementation is intentionally small, not a full kernel atomic API. Semantics rely on x86 lock-prefixed instructions and condition-code helper macros from `rmwcc.h`.

## `sources/bpf-next/tools/arch/x86/include/asm/barrier.h`
- Purpose: x86 memory barrier definitions for tools, split by 32-bit vs 64-bit ISA.
- Important symbols and deps: i386 uses locked stack-add sequences for `mb/rmb/wmb`; x86_64 uses `mfence/lfence/sfence`, plus `smp_mb/rmb/wmb` and acquire/release helpers.
- Integration/risk/study notes: on x86_64, SMP read/write barriers are compiler barriers except `smp_mb`, reflecting the architecture’s stronger memory model. Callers must distinguish full device-ordering barriers from cheap SMP helpers.

## `sources/bpf-next/tools/arch/x86/include/asm/cmpxchg.h`
- Purpose: size-generic x86 compare-and-exchange helper layer for tools.
- Important symbols and deps: `__raw_cmpxchg`, `__cmpxchg`, `cmpxchg`, size-case macros `__X86_CASE_*`, and compile-time/link-time misuse trap `__cmpxchg_wrong_size()`.
- Integration/risk/study notes: this is a macro-heavy interface that dispatches on `sizeof(*ptr)` and emits the matching `cmpxchg{b,w,l,q}`. The 32-bit build intentionally marks 64-bit case as dead code, so unsupported sizes fail loudly rather than silently truncating.
