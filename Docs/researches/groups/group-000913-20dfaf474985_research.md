## `sources/bpf-next/arch/x86/include/asm/apic.h`
- Purpose: primary x86 local-APIC interface layer; centralizes APIC/x2APIC register access, driver selection, IPI helpers, vector bitmap helpers, and topology hooks behind config guards.
- Important symbols: `struct apic` function table, global `apic`, `enum apic_intr_mode_id`, `native_apic_mem_*`, `native_apic_msr_*`, `x2apic_enabled()`, `apic_driver(sym)`, static-call declarations/wrappers like `apic_read()`, `apic_eoi()`, `__apic_send_IPI*()`.
- Dependencies/integration: pulls in APIC register defs from `apicdef.h`, feature gating from `cpufeature.h`, static-call infrastructure, posted-interrupt checks via `pi_pending_this_cpu()`, SMP/topology/boot code through many externs.
- Risks/study notes: heavy `CONFIG_X86_LOCAL_APIC` and `CONFIG_X86_X2APIC` split means callers must understand stub behavior when LAPIC is absent; `native_apic_mem_write()` uses `alternative_io()` for erratum `X86_BUG_11AP`; static-call override path (`apic_update_callback`) is hot-path sensitive and ABI-relevant for APIC driver replacements.

## `sources/bpf-next/arch/x86/include/asm/apicdef.h`
- Purpose: pure constant/bitfield definition header for local APIC, IO-APIC, xAPIC/x2APIC registers, delivery modes, LVT encodings, base addresses, and APIC-ID geometry.
- Important symbols: register offsets like `APIC_ID`, `APIC_EOI`, `APIC_ICR`; helpers like `GET_APIC_VERSION()`, `SET_XAPIC_DEST_FIELD()`, `APIC_EILVTn(n)`; base macros `APIC_BASE`, `APIC_BASE_MSR`, `XAPIC_ENABLE`, `X2APIC_ENABLE`.
- Dependencies/integration: used by APIC drivers and low-level boot/interrupt code; `APIC_BASE` depends on fixmap mapping (`fix_to_virt(FIX_APIC_BASE)`).
- Risks/study notes: many macros encode hardware semantics directly, so consumers must distinguish xAPIC MMIO vs x2APIC MSR usage; 32-bit/64-bit limits differ (`MAX_LOCAL_APIC`, `BAD_APICID`), which affects topology code.

## `sources/bpf-next/arch/x86/include/asm/apm.h`
- Purpose: inline assembly wrappers for calling legacy APM BIOS entry points in 32-bit mode.
- Important symbols: `APM_DO_ZERO_SEGS`/`APM_DO_POP_SEGS`, `apm_bios_call_asm()`, `apm_bios_call_simple_asm()`.
- Dependencies/integration: assumes external `apm_bios_entry` far-call target and x86 segment register conventions; optional `APM_ZERO_SEGS` changes segment sanitization.
- Risks/study notes: raw BIOS `lcall` path is fragile and architecture-specific; carry flag is marshaled into return state with `setc`; only visible for legacy power-management plumbing.

## `sources/bpf-next/arch/x86/include/asm/arch_hweight.h`
- Purpose: architecture-optimized popcount helpers used by generic bit weight APIs.
- Important symbols: `__arch_hweight32/16/8/64`, `ALTERNATIVE(..., popcnt..., X86_FEATURE_POPCNT)`, `REG_IN`/`REG_OUT`.
- Dependencies/integration: depends on CPUID feature bits and alternative patching to choose software fallbacks `__sw_hweight32/64` vs `POPCNT`.
- Risks/study notes: 32-bit `__arch_hweight64()` composes two 32-bit calls; 64-bit uses `popcntq`; this is a classic example of runtime-patched hot code.

## `sources/bpf-next/arch/x86/include/asm/archrandom.h`
- Purpose: exposes direct x86 hardware RNG interfaces for `RDRAND` and `RDSEED`.
- Important symbols: `RDRAND_RETRY_LOOPS`, `rdrand_long()`, `rdseed_long()`, `arch_get_random_longs()`, `arch_get_random_seed_longs()`, `x86_init_rdrand()`.
- Dependencies/integration: gated by `static_cpu_has(X86_FEATURE_RDRAND/RDSEED)` and used by higher-level random code if arch hooks are enabled.
- Risks/study notes: `rdrand_long()` retries up to 10 times but `rdseed_long()` does not; callers only get one machine word per success, so higher-level batching logic lives elsewhere.

## `sources/bpf-next/arch/x86/include/asm/asm-offsets.h`
- Purpose: thin bridge to generated offset constants.
- Important symbols: only `#include <generated/asm-offsets.h>`.
- Dependencies/integration: consumed by assembly/C mixed low-level code that needs build-generated structure offsets.
- Risks/study notes: correctness depends entirely on the generated file; this header itself carries no policy.

## `sources/bpf-next/arch/x86/include/asm/asm-prototypes.h`
- Purpose: collects extern prototypes and prerequisite headers for assembly-visible or low-level helper functions.
- Important symbols: `cmpxchg8b_emu()` declaration under `!CONFIG_X86_CX8`, `__ref_stack_chk_guard` under `CONFIG_STACKPROTECTOR`.
- Dependencies/integration: aggregates many arch headers (`ftrace`, `checksum`, `mce`, `special_insns`, `fred`, `nospec-branch`) plus generic asm prototypes.
- Risks/study notes: mostly a consolidation header; inclusion order matters because it feeds assembly-adjacent code with prototypes and macros.

## `sources/bpf-next/arch/x86/include/asm/asm.h`
- Purpose: foundational macro layer for x86 inline asm and pure assembly, plus exception-table emission helpers and call-safe constraints.
- Important symbols: stringification helpers `__ASM_FORM*`, size selectors `__ASM_SIZE`, register aliases `_ASM_AX` etc., RIP-relative helper `_ASM_RIP`, exception macros `_ASM_EXTABLE*`, `ASM_OUTPUT`, `ASM_INPUT`, `ASM_CALL_CONSTRAINT`, `rip_rel_ptr()`, `EAX_EDX_*`.
- Dependencies/integration: shared across most low-level x86 code; exception-table macros rely on `EXTABLE_SIZE` and fixup types; call constraint supports objtool/frame-pointer correctness.
- Risks/study notes: this header is ABI-shaping for inline asm conventions; many other headers rely on its operand packaging, especially alternative patching and exception-fixup emitters.

## `sources/bpf-next/arch/x86/include/asm/atomic.h`
- Purpose: x86 implementation of 32-bit `atomic_t` primitives.
- Important symbols: `arch_atomic_read/set`, arithmetic ops, test-return forms (`arch_atomic_dec_and_test`), fetch ops, bitwise ops, cmpxchg/xchg wrappers; includes either `atomic64_32.h` or `atomic64_64.h`.
- Dependencies/integration: built on `LOCK_PREFIX`, `xadd`, `arch_cmpxchg`, and `GEN_*_RMWcc` condition-code helpers.
- Risks/study notes: some ops use direct locked ALU instructions while fetch-and/or/xor use cmpxchg loops; memory ordering is x86-native plus explicit `memory` clobbers, not separate barrier primitives here.

## `sources/bpf-next/arch/x86/include/asm/atomic64_32.h`
- Purpose: 64-bit atomic implementation for 32-bit x86, mixing `cmpxchg8b` fast paths with 386 emulation alternatives.
- Important symbols: `atomic64_t`, `arch_atomic64_read_nonatomic()`, alternative-dispatch macros `alternative_atomic64`/`__alternative_atomic64`, exported helper declarations like `atomic64_add_return_cx8`, and full API (`arch_atomic64_*`).
- Dependencies/integration: depends on `arch_cmpxchg64`, alternative patching, and out-of-line assembly helpers selected by `CONFIG_X86_CX8` or runtime `X86_FEATURE_CX8`.
- Risks/study notes: `read_nonatomic()` is explicitly only safe to seed unconditional cmpxchg loops; many operations are ABI-sensitive because they call external assembly symbols with fixed register conventions.

## `sources/bpf-next/arch/x86/include/asm/atomic64_64.h`
- Purpose: native 64-bit x86 implementation of `atomic64_t` operations.
- Important symbols: `arch_atomic64_read/set/add/sub/inc/dec`, condition-return variants, `arch_atomic64_add_return`, `arch_atomic64_fetch_add`, `arch_atomic64_cmpxchg/try_cmpxchg/xchg`, bitwise ops and fetch loops.
- Dependencies/integration: uses `LOCK_PREFIX`, `xadd`, generic cmpxchg helpers, and `GEN_*_RMWcc`.
- Risks/study notes: much simpler than the 32-bit variant because 64-bit locked instructions exist; fetch-and/or/xor still use cmpxchg loops rather than specialized return-value instructions.

## `sources/bpf-next/arch/x86/include/asm/audit.h`
- Purpose: declares IA32 syscall classification tables/functions for audit subsystem use.
- Important symbols: `ia32_classify_syscall()`, class arrays `ia32_dir_class`, `ia32_write_class`, `ia32_read_class`, `ia32_chattr_class`, `ia32_signal_class`.
- Dependencies/integration: ties x86 compat syscall numbering into generic Linux audit policy evaluation.
- Risks/study notes: header is declaration-only; meaning of classes lives elsewhere.

## `sources/bpf-next/arch/x86/include/asm/barrier.h`
- Purpose: x86 memory-barrier definitions, speculation barriers, and SMP acquire/release helpers.
- Important symbols: `mb/rmb/wmb` on 32-bit, `__mb/__rmb/__wmb` on 64-bit, `array_index_mask_nospec()`, `barrier_nospec()`, `__smp_mb`, `__smp_store_release`, `__smp_load_acquire`.
- Dependencies/integration: relies on alternative patching for SSE2/lfence selection and on x86’s strong memory model for many no-op SMP barriers.
- Risks/study notes: many SMP barriers intentionally collapse to compiler barriers or nothing; correctness depends on x86 ordering guarantees, so portability assumptions must not leak out.

## `sources/bpf-next/arch/x86/include/asm/bios_ebda.h`
- Purpose: retrieves the BIOS EBDA physical address and declares BIOS-region reservation/corruption APIs.
- Important symbols: `get_bios_ebda()`, `reserve_bios_regions()`, optional `check_for_bios_corruption()` and `start_periodic_check_for_corruption()`.
- Dependencies/integration: uses `phys_to_virt(0x40E)` to read the real-mode pointer.
- Risks/study notes: direct low-memory dereference assumes early mapping semantics; corruption-check helpers stub out cleanly when `CONFIG_X86_CHECK_BIOS_CORRUPTION` is off.

## `sources/bpf-next/arch/x86/include/asm/bitops.h`
- Purpose: x86 bit operations implementation, including atomic/non-atomic bit twiddling and bit-scan helpers.
- Important symbols: `arch_set/clear/change/test_and_*_bit`, `constant_test_bit`, `variable_test_bit`, `__ffs`, `ffz`, `__fls`, `ffs`, `fls`, `fls64`, plus inclusion of hweight and instrumented generic layers.
- Dependencies/integration: uses `LOCK_PREFIX`, `__ASM_SIZE`, `GEN_BINARY_RMWcc`, and architecture bit-scan instructions (`bt`, `bsf`, `bsr`, `tzcnt`).
- Risks/study notes: `arch___test_and_clear_bit()` is only locally atomic by design and KVM relies on that exact behavior; constant vs variable bit-number paths produce materially different codegen.

## `sources/bpf-next/arch/x86/include/asm/boot.h`
- Purpose: defines boot/decompressor memory layout constants and boot-time APIs.
- Important symbols: `MIN_KERNEL_ALIGN[_LG2]`, `BOOT_HEAP_SIZE` by compression config, `BOOT_STACK_SIZE`, `BOOT_INIT_PGT_SIZE`, `BOOT_PGT_SIZE[_WARN]`, trampoline size/offset constants, `decompress_kernel()`, `trampoline_32bit_src()`.
- Dependencies/integration: depends on paging constants and boot protocol headers; used by compressed kernel and trampoline setup.
- Risks/study notes: the build-time `CONFIG_PHYSICAL_ALIGN` check is strict; 64-bit page-table sizing comments encode boot decompressor assumptions, especially around 5-level paging and KASLR.

## `sources/bpf-next/arch/x86/include/asm/bootparam_utils.h`
- Purpose: sanitizes `boot_params` from buggy bootloaders that leave unknown fields uninitialized.
- Important symbols: `BOOT_PARAM_PRESERVE`, `struct boot_params_to_save`, `sanitize_boot_params()`.
- Dependencies/integration: relies on `struct boot_params` layout and C library helpers (`memset`, `memcpy`, `offsetof`, `ARRAY_SIZE`) being available in inclusion context.
- Risks/study notes: only runs when `boot_params->sentinel` is set; preserve-list is explicit and conservative, so missing fields would be zeroed. The comment makes boot-spec compliance intent very clear.

## `sources/bpf-next/arch/x86/include/asm/bug.h`
- Purpose: x86 bug/WARN trap encoding layer, including `UD2`-based bug table entries and formatted WARN support.
- Important symbols: opcodes `ASM_UD2`, `ASM_UDB`, bug codes `BUG_UD*`, `_BUG_FLAGS`, `BUG()`, `__WARN_FLAGS`, x86-64 formatted WARN support via `DECLARE_STATIC_CALL(WARN_trap, __WARN_trap)`, `__WARN_printf`, `WARN_ONCE`.
- Dependencies/integration: plugs into generic bug infrastructure, objtool/instrumentation annotations, static calls, and `struct bug_entry` ABI.
- Risks/study notes: emitted `__bug_table` layout is binary-tooling relevant; config combinations (`CONFIG_GENERIC_BUG`, `CONFIG_DEBUG_BUGVERBOSE*`, `CONFIG_X86_64`) materially change emitted metadata.

## `sources/bpf-next/arch/x86/include/asm/bugs.h`
- Purpose: declarations for CPU bug handling helpers.
- Important symbols: `ppro_with_ram_bug()` on Intel 32-bit builds, `cpu_bugs_smt_update()`.
- Dependencies/integration: tied to processor/SMT mitigation code.
- Risks/study notes: almost entirely config-gated stubs.

## `sources/bpf-next/arch/x86/include/asm/cache.h`
- Purpose: exposes cacheline size/alignment constants and read-mostly section annotation for x86.
- Important symbols: `L1_CACHE_SHIFT/BYTES`, `__read_mostly`, `INTERNODE_CACHE_SHIFT/BYTES`, optional `__cacheline_aligned_in_smp`.
- Dependencies/integration: driven by Kconfig values like `CONFIG_X86_L1_CACHE_SHIFT` and `CONFIG_X86_INTERNODE_CACHE_SHIFT`.
- Risks/study notes: alignment macros affect structure layout and linker section placement across the tree.

## `sources/bpf-next/arch/x86/include/asm/cacheflush.h`
- Purpose: x86 cache flush API surface.
- Important symbols: `clflush_cache_range()`.
- Dependencies/integration: includes generic cacheflush plus special instruction definitions; higher layers use arch hook for explicit cacheline flushes.
- Risks/study notes: implementation is elsewhere; header indicates x86 mostly leans on coherent caches except for explicit flush instructions.

## `sources/bpf-next/arch/x86/include/asm/cacheinfo.h`
- Purpose: declares cache-control initialization and state for MTRR/PAT handling.
- Important symbols: `memory_caching_control`, `CACHE_MTRR`, `CACHE_PAT`, `cache_disable/enable`, delayed AP init helpers.
- Dependencies/integration: used by CPU init and memory-type management code.
- Risks/study notes: global `memory_caching_control` bitmask is a compact policy indicator for whether MTRR/PAT are under kernel control.

## `sources/bpf-next/arch/x86/include/asm/ce4100.h`
- Purpose: platform-specific declarations for Intel CE4100 support.
- Important symbols: `ce4100_pci_init()`, `sdv_serial_fixup()` with `CONFIG_SERIAL_8250` stub.
- Dependencies/integration: hooks into PCI and serial platform setup.
- Risks/study notes: tiny platform header; behavior mostly elsewhere.

## `sources/bpf-next/arch/x86/include/asm/cfi.h`
- Purpose: documents and exposes x86 Clang CFI / kCFI / FineIBT support model.
- Important symbols: `enum cfi_mode`, global `cfi_mode`, optional `cfi_bhi`, `CFI_OFFSET`, `cfi_get_offset()`, `cfi_get_func_hash()`, `cfi_get_func_arity()`, `decode_fineibt_insn()`, `CFI_NOSEAL`.
- Dependencies/integration: coupled to `asm/ibt.h`, trap handling, and runtime alternative patching for FineIBT.
- Risks/study notes: the long comment is essential study material because it explains binary layout transformations around function entry; offsets and sealing semantics matter for indirect-call tooling and BPF/kernel control-flow hardening.

## `sources/bpf-next/arch/x86/include/asm/checksum.h`
- Purpose: dispatch header selecting generic or x86-specific checksum implementation.
- Important symbols: feature macros `_HAVE_ARCH_COPY_AND_CSUM_FROM_USER`, `HAVE_CSUM_COPY_USER`, `_HAVE_ARCH_CSUM_AND_COPY`.
- Dependencies/integration: chooses `checksum_32.h` vs `checksum_64.h` unless `CONFIG_GENERIC_CSUM`.
- Risks/study notes: selection here determines whether networking paths use heavily optimized arch asm.

## `sources/bpf-next/arch/x86/include/asm/checksum_32.h`
- Purpose: 32-bit x86 internet checksum routines, including user-copy checksum helpers and inline IP pseudo-header logic.
- Important symbols: `csum_partial`, `csum_partial_copy_generic`, `csum_and_copy_from_user()`, `ip_fast_csum()`, `csum_fold()`, `csum_tcpudp_nofold/magic`, `csum_ipv6_magic()`, `csum_and_copy_to_user()`.
- Dependencies/integration: used by networking stack, depends on `user_access_begin/end`, `might_sleep()`, `htonl()`, and assembly carry-propagation idioms.
- Risks/study notes: interfaces assume alignment for best performance; from-user/to-user wrappers must only be used with valid user pointers or after access checks.

## `sources/bpf-next/arch/x86/include/asm/checksum_64.h`
- Purpose: 64-bit x86 checksum API and inline fast paths.
- Important symbols: `csum_fold()`, `ip_fast_csum()`, `csum_tcpudp_nofold/magic`, extern `csum_partial`, extern copy helpers, `ip_compute_csum()`, `add32_with_carry()`, `csum_ipv6_magic()`, `csum_add()`.
- Dependencies/integration: networking stack hooks; relies on 64-bit arithmetic and inline asm carry chains.
- Risks/study notes: some heavy routines are extern, implying separate assembly or tuned C implementation; inline IPv6 pseudo-header path uses 64-bit accumulation then fold.

## `sources/bpf-next/arch/x86/include/asm/clock_inlined.h`
- Purpose: arch-specific inlined clocksource/clockevent operations.
- Important symbols: `arch_inlined_clocksource_read()` returning `rdtsc_ordered()`, `arch_inlined_clockevent_set_next_coupled()` writing `MSR_IA32_TSC_DEADLINE`.
- Dependencies/integration: plugs into generic timekeeping/clockevent code for TSC-backed sources.
- Risks/study notes: assumes TSC ordering and TSC-deadline timer semantics; no fallback logic here.

## `sources/bpf-next/arch/x86/include/asm/clocksource.h`
- Purpose: x86 additions around vDSO-visible clocksource selection tracking.
- Important symbols: global `vclocks_used`, `vclock_was_used()`, `vclocks_set_used()`.
- Dependencies/integration: includes `asm/vdso/clocksource.h`; used to record which virtual clocks have been exposed/consumed.
- Risks/study notes: uses plain `READ_ONCE/WRITE_ONCE` bitmask accumulation, not atomic RMW.

## `sources/bpf-next/arch/x86/include/asm/cmdline.h`
- Purpose: x86 command-line parsing declarations.
- Important symbols: `builtin_cmdline`, `cmdline_find_option_bool()`, `cmdline_find_option()`.
- Dependencies/integration: sized by `COMMAND_LINE_SIZE` from setup headers; used during early boot option handling.
- Risks/study notes: declaration-only.

## `sources/bpf-next/arch/x86/include/asm/cmpxchg.h`
- Purpose: core x86 exchange/compare-exchange/add-exchange primitive layer for all scalar sizes.
- Important symbols: compile-time error stubs `__xchg_wrong_size` etc., size tags `__X86_CASE_*`, `__xchg_op`, `arch_xchg`, `__raw_cmpxchg`, `arch_cmpxchg`, `__raw_try_cmpxchg`, `arch_try_cmpxchg`, `xadd`.
- Dependencies/integration: foundational for atomics, locks, refcounts, and many lockless structures; includes 32/64-bit specializations.
- Risks/study notes: macros are type-generic but size-restricted; wrong-size failures are deliberate link/compile traps. Lock prefix semantics differ between operations (`xchg` is implicitly locked).

## `sources/bpf-next/arch/x86/include/asm/cmpxchg_32.h`
- Purpose: 32-bit-specific 64-bit cmpxchg support via `cmpxchg8b` or emulation.
- Important symbols: `union __u64_halves`, `__cmpxchg64`, `__try_cmpxchg64`, emulation-enabled `arch_cmpxchg64`/`arch_try_cmpxchg64`, `system_has_cmpxchg64()`.
- Dependencies/integration: can call `cmpxchg8b_emu` through `ALTERNATIVE` when `CONFIG_X86_CX8` is absent or runtime feature missing.
- Risks/study notes: register allocation is fixed (`a/d` old, `b/c` new); this is critical ABI glue for 64-bit atomics on 32-bit kernels.

## `sources/bpf-next/arch/x86/include/asm/cmpxchg_64.h`
- Purpose: 64-bit-specific wrappers for 64-bit cmpxchg plus native 128-bit cmpxchg16b support.
- Important symbols: `arch_cmpxchg64*`, `union __u128_halves`, `arch_cmpxchg128`, `arch_try_cmpxchg128`, `system_has_cmpxchg128()`.
- Dependencies/integration: 64-bit scalar ops reuse generic `arch_cmpxchg`; 128-bit ops require `cmpxchg16b` and fixed register ABI.
- Risks/study notes: 128-bit helpers are especially binary-sensitive and used by higher-level lock-free code only on CX16-capable hardware.

## `sources/bpf-next/arch/x86/include/asm/coco.h`
- Purpose: minimal x86 confidential-computing abstraction.
- Important symbols: `enum cc_vendor`, globals `cc_vendor`, `cc_mask`, `cc_get_mask()`, `cc_set_mask()`, `cc_mkenc()`, `cc_mkdec()`, `cc_random_init()`.
- Dependencies/integration: enabled by `CONFIG_ARCH_HAS_CC_PLATFORM`; otherwise compiles to identity/no-op helpers.
- Risks/study notes: header only exposes mask/tag conversion contract; actual encryption semantics live elsewhere.

## `sources/bpf-next/arch/x86/include/asm/compat.h`
- Purpose: defines x86 compat ABI types, 32-bit stat/statfs layouts, and syscall-mode helpers for IA32/x32.
- Important symbols: compat typedefs, `struct compat_stat`, `struct compat_statfs`, `in_x32_syscall()`, `in_32bit_syscall()`, `in_compat_syscall()`, `compat_need_64bit_alignment_fixup`, optional `copy_siginfo_to_user32()`.
- Dependencies/integration: bridges native kernel code to 32-bit user ABI; depends on `task_pt_regs(current)->orig_ax` and syscall-bit conventions.
- Risks/study notes: x32 detection is encoded in syscall-number high bit, not ELF machine alone; structure layouts are ABI-critical.

## `sources/bpf-next/arch/x86/include/asm/cpu.h`
- Purpose: CPU-management declarations for x86-specific init, detection, and split-lock/bus-lock handling.
- Important symbols: `cpu_physical_id()` fallback, `soft_restart_cpu()`, `ap_init_aperfmperf()`, `mwait_usable()`, `x86_family/model/stepping()`, split-lock handlers, `init_ia32_feat_ctl()`, `cet_disable()`, microcode helpers, `cpus_stop_mask`.
- Dependencies/integration: used by CPU hotplug, init, exception handling, CET, and microcode update code.
- Risks/study notes: many helpers are config-gated stubs; split-lock path touches exception/pt_regs handling, so it is security/perf sensitive.

## `sources/bpf-next/arch/x86/include/asm/cpu_device_id.h`
- Purpose: macro DSL for matching x86 CPUs by vendor/family/model/stepping/feature/type.
- Important symbols: VFM encoding helpers `VFM_*`, `VFM_MAKE`, match macros `X86_MATCH_CPU`, `X86_MATCH_VENDOR_FAM_MODEL`, `X86_MATCH_VFM_*`, `x86_match_cpu()`, `x86_match_min_microcode_rev()`.
- Dependencies/integration: feeds drivers and mitigation code that want declarative CPU tables similar to PCI IDs.
- Risks/study notes: comments explain why `<linux/bitfield.h>` is avoided in initializers; `driver_data` is stored as `unsigned long`, so pointer/int casting conventions matter.

## `sources/bpf-next/arch/x86/include/asm/cpu_entry_area.h`
- Purpose: defines the per-CPU entry-area virtual layout used by entry code, stacks, GDT/TSS aliases, and debug-store mappings.
- Important symbols: `struct cpu_entry_area`, x86-64 exception-stack macros `ESTACKS_MEMBERS`, `CEA_ESTACK_*`, `struct cea_exception_stacks`, per-CPU pointers `cpu_entry_area`/`cea_exception_stacks`, `cpu_entry_stack()`.
- Dependencies/integration: consumed by entry/IDT/TSS code and page-table setup; tied to `pgtable_areas.h`, `entry_stack_page`, Intel DS buffers, and confidential-computing VC stacks.
- Risks/study notes: layout/order is architectural and comment-sensitive, especially IST stack ordering and guard-page mapping assumptions.

## `sources/bpf-next/arch/x86/include/asm/cpufeature.h`
- Purpose: runtime and static CPU feature test/manipulation API.
- Important symbols: CPUID word enum `cpuid_leafs`, `x86_cap_flags`, `x86_bug_flags`, `cpu_has`, `this_cpu_has`, `cpu_feature_enabled`, `boot_cpu_has`, `setup_force_cpu_cap()`, `_static_cpu_has()`, bug aliases.
- Dependencies/integration: relies on `boot_cpu_data.x86_capability`, generic bitops, and alternative patching to make `static_cpu_has()` patchable/cheap.
- Risks/study notes: distinction between `cpu_has()` and `cpu_feature_enabled()` matters: the latter models kernel-supported/usable features, not raw hardware presence.

## `sources/bpf-next/arch/x86/include/asm/cpufeatures.h`
- Purpose: master list of x86 capability and bug bit numbers.
- Important symbols: `NCAPINTS`, `NBUGINTS`, hundreds of `X86_FEATURE_*` and `X86_BUG_*` definitions spanning CPUID leaves plus Linux-synthesized bits.
- Dependencies/integration: this is the canonical numbering backing `x86_capability`, `/proc/cpuinfo`, alternative patching, mitigations, and driver matching.
- Risks/study notes: comments distinguish user-visible `/proc/cpuinfo` strings from internal-only bits; adding/changing entries has broad ABI/tooling impact because bit positions are stable contracts inside the kernel.

## `sources/bpf-next/arch/x86/include/asm/cpuid/api.h`
- Purpose: raw and wrapped CPUID access API, including subleaf helpers and hypervisor/base discovery.
- Important symbols: `native_cpuid()`, `cpuid()`, `cpuid_count()`, `cpuid_eax/ebx/ecx/edx`, `cpuid_leaf/subleaf` macros, `cpuid_function_is_indexed()`, `cpuid_base_hypervisor()`, `cpuid_leaf_0x2()`, `for_each_cpuid_0x2_desc()`, `cpuid_amd_hygon_has_l3_cache()`.
- Dependencies/integration: may route through paravirt `__cpuid`; descriptor parsing depends on tables in `cpuid/types.h`.
- Risks/study notes: the `memcmp` avoidance comment in `cpuid_base_hypervisor()` is important for early boot/instrumentation safety; `cpuid_leaf_0x2()` sanitizes invalid descriptor bytes before iteration.

## `sources/bpf-next/arch/x86/include/asm/cpuid/types.h`
- Purpose: type definitions for CPUID register groups and descriptor parsing.
- Important symbols: `struct cpuid_regs`, `enum cpuid_regs_idx`, leaf constants `CPUID_LEAF_*`, `union leaf_0x2_regs`, cache/TLB descriptor enums, `struct leaf_0x2_table`, `cpuid_0x2_table`, `TLB_0x63_2M_4M_ENTRIES`.
- Dependencies/integration: used by `cpuid/api.h` and cache/TLB discovery code.
- Risks/study notes: packed 1-byte enums and shared union fields mean layout stability matters; the cache vs TLB type-space separation is explicitly enforced.

## `sources/bpf-next/arch/x86/include/asm/cpuidle_haltpoll.h`
- Purpose: declares x86 haltpoll enable/disable hooks.
- Important symbols: `arch_haltpoll_enable()`, `arch_haltpoll_disable()`.
- Dependencies/integration: used by cpuidle haltpoll driver.
- Risks/study notes: declaration-only.

## `sources/bpf-next/arch/x86/include/asm/cpumask.h`
- Purpose: x86-specialized cpumask helpers for very early/offline-safe CPU state queries.
- Important symbols: `setup_cpu_local_masks()`, `arch_cpu_online()`, `arch_cpumask_clear_cpu()`, `arch_cpu_is_offline()`.
- Dependencies/integration: uses `arch_test_bit`/`arch_clear_bit` on `cpu_online_mask`; comments call out NMI/MCE early use.
- Risks/study notes: `NR_CPUS == 1` compiles to trivial constants; these helpers avoid generic instrumentation overhead in sensitive paths.

## `sources/bpf-next/arch/x86/include/asm/crash.h`
- Purpose: x86 crashkernel/kexec crash declarations.
- Important symbols: `crash_load_segments()`, `crash_setup_memmap_entries()`, `crash_smp_send_stop()`.
- Dependencies/integration: used by kexec/kdump code and boot-param population for second kernel.
- Risks/study notes: declaration-only.

## `sources/bpf-next/arch/x86/include/asm/crash_reserve.h`
- Purpose: crashkernel reservation limits and defaults for x86.
- Important symbols: `CRASH_ALIGN`, `CRASH_ADDR_LOW_MAX`, `CRASH_ADDR_HIGH_MAX`, `DEFAULT_CRASH_KERNEL_LOW_SIZE`, `crash_low_size_default()`, `HAVE_ARCH_ADD_CRASH_RES_TO_IOMEM_EARLY`.
- Dependencies/integration: depends on `swiotlb_size_or_default()` and paging-mode constraints.
- Risks/study notes: 64-bit high limit is capped at 64 TB to support jumps from 5-level to 4-level paging; low-memory default reserves extra space for SWIOTLB.

## `sources/bpf-next/arch/x86/include/asm/current.h`
- Purpose: fast `current` task retrieval for x86.
- Important symbols: per-CPU `current_task`, const-qualified alias `const_current_task`, `get_current()`, macro `current`.
- Dependencies/integration: chooses between segment-based fast access (`CONFIG_USE_X86_SEG_SUPPORT`) and regular percpu stable reads.
- Risks/study notes: the const-qualified alias is a linker trick; this is central hot-path ABI for all kernel code using `current`.

## `sources/bpf-next/arch/x86/include/asm/debugreg.h`
- Purpose: accessors and helpers for x86 debug registers DR0-DR7 and DEBUGCTL MSR state.
- Important symbols: `DR7_FIXED_1`, `native_get_debugreg()`, `native_set_debugreg()`, `hw_breakpoint_disable()`, `hw_breakpoint_active()`, `local_db_save()/restore()`, AMD address-mask helpers, `get_debugctlmsr()`, `update_debugctlmsr()`.
- Dependencies/integration: used by ptrace/hw-breakpoint/entry code; depends on percpu `cpu_dr7`, MSR helpers, and feature bits.
- Risks/study notes: comments explain why DR7 accesses are `asm volatile` under SEV-ES/#VC concerns; `local_db_save()` intentionally skips work in some hypervisor cases.

## `sources/bpf-next/arch/x86/include/asm/delay.h`
- Purpose: x86 delay calibration/backend selection declarations.
- Important symbols: `use_tsc_delay()`, `use_tpause_delay()`, `use_mwaitx_delay()`.
- Dependencies/integration: hooks into generic delay-loop infrastructure.
- Risks/study notes: declaration-only.

## `sources/bpf-next/arch/x86/include/asm/desc.h`
- Purpose: high-level descriptor-table management for GDT/LDT/IDT/TSS.
- Important symbols: `fill_ldt()`, `struct gdt_page`, `get_cpu_gdt_rw/ro()`, `pack_gate()`, `native_write_*_entry()`, `set_tssldt_descriptor()`, `set_tss_desc()`, `native_set_ldt()`, `native_load_gdt/idt`, `native_load_tr_desc()`, `force_reload_TR()`, `refresh_tss_limit()`, `invalidate_tss_limit()`, `init_idt_data()`, `idt_init_desc()`.
- Dependencies/integration: deeply tied to `desc_defs.h`, CPU entry area, per-CPU GDT pages, paravirt hooks, TIF_IO_BITMAP, and early IDT setup.
- Risks/study notes: x86-64 read-only GDT remapping forces special `LTR` handling; TSS limit caching and invalidation are subtle and security-relevant for IO bitmap enforcement.

## `sources/bpf-next/arch/x86/include/asm/desc_defs.h`
- Purpose: low-level structures and flag constants for segment descriptors, gate descriptors, and descriptor pointers.
- Important symbols: `_DESC_*` flag families, `DESC_*` presets, `struct desc_struct`, `GDT_ENTRY_INIT`, `struct ldttss_desc`, `struct idt_bits`, `struct gate_struct`, `gate_offset()`, `struct desc_ptr`, `BOOT_IDT_ENTRIES`, `AR_*`.
- Dependencies/integration: foundational layout header used by descriptor manipulation code and assembly.
- Risks/study notes: packed structure layouts are architectural ABI; any mismatch would break hardware interpretation and assembly offsets.

## `sources/bpf-next/arch/x86/include/asm/device.h`
- Purpose: placeholder arch-specific device archdata definitions for x86.
- Important symbols: empty `struct dev_archdata`, empty `struct pdev_archdata`.
- Dependencies/integration: satisfies generic device model type requirements.
- Risks/study notes: intentionally empty.

## `sources/bpf-next/arch/x86/include/asm/div64.h`
- Purpose: x86-optimized division/multiply helpers, with radically different 32-bit vs 64-bit implementations.
- Important symbols: 32-bit `do_div`, `div_u64_rem`, optional `mul_u32_u32`, `add_u64_u32`; 64-bit `mul_u64_add_u64_div_u64`, `mul_u64_u32_div`.
- Dependencies/integration: used across timing/accounting/math code; 32-bit version overrides generic `__div64_32`.
- Risks/study notes: `do_div` mutates dividend in place and returns remainder, which is a notorious kernel API quirk; 64-bit helper notes possible `#DE` overflow on oversized quotient.

## `sources/bpf-next/arch/x86/include/asm/dma-mapping.h`
- Purpose: exposes active x86 DMA mapping ops pointer.
- Important symbols: global `dma_ops`, `get_arch_dma_ops()`.
- Dependencies/integration: used by generic DMA layer to obtain arch implementation.
- Risks/study notes: tiny but central indirection point.

## `sources/bpf-next/arch/x86/include/asm/dma.h`
- Purpose: ISA DMA controller definitions and inline programming helpers for 8237-compatible DMA.
- Important symbols: controller/register constants, DMA mode values, `claim_dma_lock()/release_dma_lock()`, `enable_dma()`, `disable_dma()`, `clear_dma_ff()`, `set_dma_mode()`, `set_dma_page()`, `set_dma_addr()`, `set_dma_count()`, `get_dma_residue()`, request/free prototypes.
- Dependencies/integration: uses port I/O helpers and optional ISA DMA lock; relevant for legacy drivers and low-memory DMA constraints.
- Risks/study notes: comments are essential: channel width differences, boundary limits, low-16MB restriction, and page/count encoding rules are hardware-critical.

## `sources/bpf-next/arch/x86/include/asm/dmi.h`
- Purpose: x86 DMI early-memory allocation/remap helpers.
- Important symbols: `dmi_alloc()`, `dmi_early_remap/unmap`, `dmi_remap/unmap`.
- Dependencies/integration: uses `extend_brk()` and early memory mapping APIs; DMI is initialized very early.
- Risks/study notes: `dmi_alloc()` is `__init` and uses early boot allocator semantics only.

## `sources/bpf-next/arch/x86/include/asm/doublefault.h`
- Purpose: double-fault support declarations.
- Important symbols: `doublefault_init_cpu_tss()` on 32-bit, `doublefault_shim()`.
- Dependencies/integration: hooks into early TSS/IDT setup and exception entry.
- Risks/study notes: 64-bit has no init helper here because its handling differs; `doublefault_shim` is marked `__noreturn`.

## `sources/bpf-next/arch/x86/include/asm/dwarf2.h`
- Purpose: assembly-only convenience macros for emitting DWARF CFI directives.
- Important symbols: `CFI_*` aliases and `.cfi_sections` policy choosing `.debug_frame` or both `.eh_frame`/`.debug_frame` for vDSO.
- Dependencies/integration: intended only for pure assembly; warns otherwise.
- Risks/study notes: emitted unwind section choice affects offline debug info and vDSO runtime unwinding.

## `sources/bpf-next/arch/x86/include/asm/e820/api.h`
- Purpose: public API for x86 E820 memory map management.
- Important symbols: global tables `e820_table`, `_kexec`, `_firmware`; query/update functions `e820__mapped_*`, `e820__range_*`, `e820__update_table()`, RAM-end helpers, memblock reservation/setup, memory-setup and PCI-gap helpers, `is_ISA_range()`.
- Dependencies/integration: used by early boot memory discovery, memblock, kexec, hibernation/nosave, and resource reservation.
- Risks/study notes: table mutation and deduplication are centralized here; callers should distinguish raw firmware table vs normalized table.

## `sources/bpf-next/arch/x86/include/asm/e820/types.h`
- Purpose: defines E820 entry types, table structures, and legacy physical-address region constants.
- Important symbols: `enum e820_type`, `struct e820_entry`, `E820_MAX_ENTRIES`, `struct e820_table`, `ISA_START_ADDRESS`, `BIOS_BEGIN`, `HIGH_MEMORY`, `BIOS_ROM_BASE`.
- Dependencies/integration: used by `e820/api.h`, boot params, EFI map translation, and memory-resource code.
- Risks/study notes: `E820_MAX_ENTRIES` is heuristic (`ZEROPAGE + 3*MAX_NUMNODES`), reflecting firmware scalability concerns; entry packing matters for boot data interchange.

## `sources/bpf-next/arch/x86/include/asm/edac.h`
- Purpose: EDAC helper for atomic scrub of memory.
- Important symbols: `edac_atomic_scrub()`.
- Dependencies/integration: uses `lock addl $0, mem` loop to force safe read-modify-write on 32-bit words.
- Risks/study notes: the comment states SMP/DMA/interrupt safety intent; size is handled in 4-byte units only.

## `sources/bpf-next/arch/x86/include/asm/efi.h`
- Purpose: very broad x86 EFI interface covering runtime mapping policy, mixed-mode thunking, FPU handling, page-table setup, runtime calls, and EFI memmap plumbing.
- Important symbols: loader signatures, `EFI_UNACCEPTED_UNIT_SIZE`, argument-count macros `__efi_nargs*`, `efi_fpu_begin/end()`, 64-bit runtime call path `__efi_call` and `arch_efi_call_virt`, mixed-mode helpers `efi64_thunk`, `efi_is_mixed()`, `efi_runtime_supported()`, `efi_fn_call`/`efi_mixed_call`, numerous remap/page-table/memmap externs, runtime map copy helpers.
- Dependencies/integration: ties together EFI core, FPU state, IBT toggling, KASAN quirks, page tables, mixed 32/64-bit firmware ABI, boot params, and secure boot mode.
- Risks/study notes: the mixed-mode thunk argument-mapping macros are the most subtle part; they encode calling-convention translation for many EFI protocols and are ABI-critical. Runtime services VA stability and `efi_disable_ibt_for_runtime` are also important design points.

## `sources/bpf-next/arch/x86/include/asm/elf.h`
- Purpose: x86 ELF ABI glue for exec, core dumps, auxv, vDSO exposure, and personality setup across x86_32, x86_64, IA32 compat, and x32.
- Important symbols: relocation constants, `ELF_CLASS/DATA/ARCH`, `elf_check_arch()`, `ELF_PLAT_INIT`, `ELF_CORE_COPY_REGS`, `ELF_ET_DYN_BASE`, `ELF_HWCAP/HWCAP2`, `mmap_is_ia32()`, `ARCH_DLINFO*`, `compat_arch_setup_additional_pages()`, `arch_syscall_is_vdso_sigreturn()`, `struct va_alignment`.
- Dependencies/integration: connects binfmt_elf, ptrace/core-dump register formats, vDSO mapping, personality switching, and address-space randomization.
- Risks/study notes: this file is highly ABI-sensitive; compat/x32 distinctions are especially subtle. The long `elf_read_implies_exec()` comment is key for executable-stack semantics on x86.

## `sources/bpf-next/arch/x86/include/asm/elfcore-compat.h`
- Purpose: compat core-dump register/status layout support on amd64.
- Important symbols: `compat_elf_gregset_t`, `struct i386_elf_prstatus`, `PRSTATUS_SIZE`, `SET_PR_FPVALID`.
- Dependencies/integration: depends on whether current task is true 32-bit IA32 vs x32/64-bit-reg compat.
- Risks/study notes: layout selection is dynamic based on current task mode, so dump writers must honor these macros rather than hardcoding sizes.

## `sources/bpf-next/arch/x86/include/asm/emergency-restart.h`
- Purpose: declaration for architecture emergency restart routine.
- Important symbols: `machine_emergency_restart()`.
- Dependencies/integration: used by generic reboot/panic paths.
- Risks/study notes: declaration-only.

## `sources/bpf-next/arch/x86/include/asm/emulate_prefix.h`
- Purpose: defines magic byte prefixes used by hypervisors to trigger instruction emulation.
- Important symbols: `__XEN_EMULATE_PREFIX`, `__KVM_EMULATE_PREFIX`.
- Dependencies/integration: consumed by low-level paravirt/hypervisor interaction code.
- Risks/study notes: comment notes these sequences are not ideal whole-instruction encodings; instruction stream disruption is intentional tradeoff.

## `sources/bpf-next/arch/x86/include/asm/enclu.h`
- Purpose: SGX `ENCLU` leaf constants.
- Important symbols: `EENTER`, `ERESUME`, `EEXIT`.
- Dependencies/integration: used by SGX enclave entry/exit code.
- Risks/study notes: minimal constant header.

## `sources/bpf-next/arch/x86/include/asm/entry-common.h`
- Purpose: common helpers for entry/exit to user mode on x86.
- Important symbols: `arch_enter_from_user_mode()`, `arch_exit_work()`, `arch_exit_to_user_mode_prepare()`, `arch_exit_to_user_mode()`.
- Dependencies/integration: ties together debug-entry checks, user-return notifiers, IO bitmap reload, lazy FPU restore, FRED stack update, compat status cleanup, and IBPB-on-exit mitigation.
- Risks/study notes: this is security-sensitive glue: speculation barriers, FPU state assertions, and compat flag clearing all happen at privilege-boundary transitions.

## `sources/bpf-next/arch/x86/include/asm/espfix.h`
- Purpose: declarations for espfix64 support.
- Important symbols: per-CPU `espfix_stack`, `espfix_waddr`, `init_espfix_bsp()`, `init_espfix_ap()`.
- Dependencies/integration: only active under `CONFIG_X86_ESPFIX64`; otherwise AP init is stubbed.
- Risks/study notes: related to historical segment/IRET corner cases; header itself is just the interface.

## `sources/bpf-next/arch/x86/include/asm/exec.h`
- Purpose: placeholder header noting `arch_align_stack()` definition site.
- Important symbols: none.
- Dependencies/integration: likely retained for include-structure compatibility.
- Risks/study notes: no implementation content in this slice.

## `sources/bpf-next/arch/x86/include/asm/extable.h`
- Purpose: x86 exception-table entry format and fixup handler declarations.
- Important symbols: `struct exception_table_entry { int insn, fixup, data; }`, `ARCH_HAS_RELATIVE_EXTABLE`, `swap_ex_entry_fixup()`, `fixup_exception()`, `ex_get_fixup_type()`, `early_fixup_exception()`, `ex_handler_msr_mce()`, optional `ex_handler_bpf()`.
- Dependencies/integration: consumed by fault handling, objtool/emitted extable metadata, machine-check-specific handlers, and x86-64 BPF JIT exception recovery.
- Risks/study notes: relative extable encoding is binary-tooling relevant; handler selection is keyed by the third `data` field type selector, matching emit macros from `asm.h`.
