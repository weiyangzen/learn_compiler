## `sources/bpf-next/arch/arm/probes/uprobes/Makefile`
- Builds ARM uprobes support only when `CONFIG_UPROBES=y`, linking `core.o` and `actions-arm.o`.
- Integration is minimal but important: this is the architecture-specific hook point that plugs ARM decode/single-step logic into generic uprobes.

## `sources/bpf-next/arch/arm/probes/uprobes/actions-arm.c`
- Purpose: ARM-specific decode helpers for uprobes when probed instructions read or write `PC`, especially for IXOL execution where literal `PC` semantics would otherwise break.
- Key symbols are `uprobes_substitute_pc()`, `decode_pc_ro()`, `decode_wb_pc()`, `uprobe_decode_ldmstm()`, and the `uprobes_probes_actions[]` dispatch table. Dependencies are the ARM probe decoder interfaces from `../decode*.h` plus `struct arch_uprobe`; the main risk is correctness around register substitution and `PC/LR` aliasing for load/store-multiple and writeback cases.

## `sources/bpf-next/arch/arm/probes/uprobes/core.c`
- Implements the ARM arch hooks expected by generic uprobes: breakpoint encoding/recognition (`is_swbp_insn`, `set_swbp`), instruction analysis (`arch_uprobe_analyze_insn`), IXOL copy/setup/teardown, trap handling, and undef-hook registration at `device_initcall`.
- Important dependencies are ARM opcode helpers, the ARM probe decoder, `undef_hook`, and thread `trap_no` state. Study the `bpinsn` condition-code preservation, the “Thumb not yet support” rejection, and the use of `UPROBE_TRAP_NR` as a sentinel; risks are mis-restoring `trap_no`, mishandling simulated vs. single-step paths, or incorrect PC advance (`+4` on ARM state).

## `sources/bpf-next/arch/arm/probes/uprobes/core.h`
- Small interface header exporting the ARM uprobes decoder entry points and `uprobes_probes_actions[]`.
- Its role is purely glue between `core.c`, `actions-arm.c`, and the shared ARM probe decoder; notable study point is that decode helpers are split by operand class (`decode_pc_ro`, `decode_wb_pc`, `decode_ldr`, etc.), mirroring decoder table entries.

## `sources/bpf-next/arch/arm/tools/Makefile`
- Generates ARM syscall-related build artifacts: assembly call tables (`calls-oabi.S`, `calls-eabi.S`), kernel header `unistd-nr.h`, UAPI syscall headers, and `mach-types.h`.
- Dependencies are `syscall.tbl`, shell generators under `scripts/`, and `syscallnr.sh`. Integration role is ABI generation; risks are mostly build/ABI drift if `syscall.tbl` format changes or generated outputs are consumed by mixed OABI/EABI configurations.

## `sources/bpf-next/arch/arm/tools/syscall.tbl`
- Declarative ABI table for ARM syscall numbers, including `common`, `oabi`, and `eabi` namespaces plus optional compat entry points.
- This file is the source of truth for generated syscall headers and dispatch assembly. Study notes: reserved holes and comments are semantically meaningful, several entries carry OABI-specific shims, and changes here are ABI-sensitive and must preserve numbering.

## `sources/bpf-next/arch/arm/tools/syscallnr.sh`
- Shell generator that computes `__NR_syscalls` from the highest syscall number, then rounds upward using an alignment growth rule intended to cover syscall table padding.
- Dependencies are standard shell tools (`grep`, `sort`, `tail`, `basename`, `sed`). The main risk is non-obvious alignment logic: it iterates over all parsed lines but effectively emits the final aligned maximum only, so table format changes or malformed numeric fields could silently skew the generated limit.

## `sources/bpf-next/arch/arm/vdso/Makefile`
- Builds the ARM 32-bit vDSO shared object, its embedded object wrapper, linker script, and host helper `vdsomunge`.
- Important configuration is `CONFIG_VDSO`, forced `-fPIC`, `-O2` for `vgettimeofday.o` to avoid libgcc, BE8-specific linker flags, and the post-link `vdsomunge` step. Integration risk is ABI/toolchain sensitivity: linker script, symbol versions, and float ABI munging must all line up.

## `sources/bpf-next/arch/arm/vdso/note.c`
- Supplies ELF note sections for the vDSO PT_NOTE segment using `ELFNOTE32("Linux", 0, LINUX_VERSION_CODE)` and `BUILD_SALT`.
- Integration is build-time metadata only, but it matters for userland inspection/debugging; dependency surface is the generic ELF note/build-salt infrastructure.

## `sources/bpf-next/arch/arm/vdso/vdso.S`
- Embeds the built `vdso.so` blob into the kernel image between page-aligned `vdso_start`/`vdso_end` symbols in a read-only-after-init section.
- Its role is packaging, not logic. Study note: `.incbin` ties runtime delivery directly to the build artifact, so alignment and section placement are the key details.

## `sources/bpf-next/arch/arm/vdso/vdso.lds.S`
- Custom linker script for the ARM vDSO shared object: defines segment layout, discards writable sections, forces one executable `PT_LOAD`, and publishes versioned symbols such as `__vdso_clock_gettime` and `__vdso_gettimeofday`.
- Dependencies are architecture headers like `asm/vdso.h` and `vdso/datapage.h`. Main risks are ABI breakage from symbol/version changes and loader issues from segment/header layout changes.

## `sources/bpf-next/arch/arm/vdso/vdsomunge.c`
- Host-side ELF rewriter that copies a 32-bit ARM shared object and clears `EF_ARM_ABI_FLOAT_SOFT` if present, while rejecting hard-float-tagged or unsupported binaries.
- Important symbols/functions: `read_elf_word/half`, `write_elf_word`, `cleanup`, and direct `Elf32_Ehdr` validation. This is ABI tooling rather than runtime code; the risk is narrow but critical, since wrong endianness/class handling or header corruption would produce an unusable vDSO.

## `sources/bpf-next/arch/arm/vdso/vgettimeofday.c`
- Thin ARM vDSO entry points forwarding to generic `__cvdso_*` helpers for 32-bit and 64-bit time APIs, plus dummy `__aeabi_unwind_cpp_pr*` stubs to satisfy compiler-emitted references.
- Integration depends on `vdso/gettime.h` and the symbol exports declared in the linker script. Study note: the file is intentionally minimal, so ABI surface and toolchain quirks matter more than algorithmic complexity.

## `sources/bpf-next/arch/arm/vfp/Makefile`
- Builds the ARM VFP subsystem from `vfpmodule.o`, `vfphw.o`, `vfpsingle.o`, and `vfpdouble.o`.
- Integration role is straightforward aggregation; debug flags are present but commented out, indicating the codebase historically relies on `DEBUG`-gated tracing.

## `sources/bpf-next/arch/arm/vfp/vfp.h`
- Core internal header for ARM VFP emulation/state handling: bit-manipulation helpers, 128-bit arithmetic helpers, unpacked `vfp_single`/`vfp_double` representations, type classification macros, ABI register access prototypes, and operation table definitions.
- Dependencies include inline ARM asm, `do_div`, and FPSCR/FPEXC semantics from `asm/vfp.h`. This file is the conceptual backbone of `vfpsingle.c`/`vfpdouble.c`; risks are numeric corner cases, denormal/NaN handling, and the inline-asm helpers whose correctness is assumed everywhere else.

## `sources/bpf-next/arch/arm/vfp/vfpdouble.c`
- Software emulation for double-precision VFP operations: normalize/round, NaN propagation, comparisons, conversions, sqrt/div/add/mul/macc families, and vector iteration in `vfp_double_cpdo()`.
- Important structures are `fops[]`, `fops_ext[]`, and helpers like `vfp_double_normaliseround`, `vfp_double_add`, `vfp_double_multiply`, `vfp_propagate_nan`. Integration depends on `vfpinstr.h`, register accessors in `vfphw.S`, and FPSCR semantics; main risks are IEEE-754 edge cases, exception flag propagation, and vector-lane stepping logic.

## `sources/bpf-next/arch/arm/vfp/vfphw.S`
- Low-level assembly for saving/restoring VFP hardware state and reading/writing scalar and double registers via jump-table dispatch.
- Key entry points are `vfp_load_state`, `vfp_save_state`, `vfp_get_float/put_float`, and `vfp_get_double/put_double`. Integration is foundational for lazy context switching and software emulation; risks are register indexing, VFPv2/VFPv3 split handling, and preserving extra exception state (`FPINST`, `FPINST2`) only when required.

## `sources/bpf-next/arch/arm/vfp/vfpinstr.h`
- Defines ARM VFP instruction decoding masks, opcode constants, register extractors, FPSCR flag bits, and inline `fmrx`/`fmxr` helpers.
- This header is the decode contract for `vfpmodule.c`, `vfpsingle.c`, and `vfpdouble.c`. Study notes: `FOP_TO_IDX`/`FEXT_TO_IDX` compress opcode fields into dispatch-table indices, so any misunderstanding here misroutes emulation.

## `sources/bpf-next/arch/arm/vfp/vfpmodule.c`
- Main VFP subsystem manager: detects hardware, registers undef hooks, lazily saves/restores per-thread VFP state, handles bounce/emulation paths, CPU PM/hotplug, signal save/restore, and optional kernel-mode NEON access.
- Important symbols include `vfp_current_hw_state`, `vfp_notifier`, `vfp_support_entry`, `VFP_bounce`, `vfp_sync_hwstate`, `kernel_neon_begin/end`, and `vfp_init`. Dependencies are broad (`undef_hook`, per-thread state, cpuhp, perf, PM, NEON/VFP register macros); key risks are concurrency/state ownership across CPU migration, correctly distinguishing synchronous vs. asynchronous exceptions, and not corrupting user VFP state during kernel NEON use.

## `sources/bpf-next/arch/arm/vfp/vfpsingle.c`
- Software emulation for single-precision VFP operations, mirroring the double-precision file: normalize/round, sqrt/div/add/mul/macc, comparisons, conversions, and vector iteration in `vfp_single_cpdo()`.
- Key helpers are `vfp_single_normaliseround`, `vfp_single_add`, `vfp_single_multiply`, `vfp_estimate_sqrt_significand`, and the `fops`/`fops_ext` tables. Integration mirrors the double path; risks are denormal handling, saturation/rounding edge cases, and keeping single/double semantics aligned where the architecture expects consistency.

## `sources/bpf-next/arch/arm/xen/Makefile`
- Builds ARM Xen guest support from `enlighten.o`, `hypercall.o`, `grant-table.o`, `p2m.o`, and `mm.o`.
- Integration role is architectural composition: these are the ARM-side guest runtime, hypercall ABI stubs, grant/p2m mapping pieces, and DMA handling.

## `sources/bpf-next/arch/arm/xen/enlighten.c`
- Main ARM Xen guest initialization/runtime file: detects Xen via DT, sets domain type/flags, maps shared info, allocates/registers per-CPU `vcpu_info`, sets up event IRQs, grant frames, reboot/poweroff hooks, wallclock sync, runstate setup, and EFI/ACPI/DT-specific boot plumbing.
- Important symbols include `xen_start_info`, `xen_domain_type`, `HYPERVISOR_shared_info`, `xen_starting_cpu`, `xen_guest_init`, and `xen_late_init`. Dependencies span Xen hypercalls, DT/ACPI, pvclock, CPU hotplug, IRQs, and optional Xen virtio; risks are boot-order sensitivity, partial-init cleanup gaps, and the split between DT and ACPI callback IRQ/grant-table discovery.

## `sources/bpf-next/arch/arm/xen/grant-table.c`
- ARM-specific grant-table arch hooks are mostly stubs: mapping shared/status frames returns `-ENOSYS`, unmap is no-op, init succeeds.
- Integration note: this signals that ARM uses other paths for grant setup or does not support these specific generic callbacks here. The main study point is what higher layers tolerate `-ENOSYS`; risk is feature assumptions in grant-table code that expect non-stub arch support.

## `sources/bpf-next/arch/arm/xen/hypercall.S`
- Assembly wrappers for Xen ARM hypercalls using `hvc` with immediate `0xEA1`, matching Xen’s ARM calling convention where arg5 lives in `r4` and hypercall number in `r12`.
- Key exports are `HYPERVISOR_*` wrappers and `privcmd_call`. Integration is ABI-critical; study notes are the special userspace access enable/disable around `privcmd_call` and the manual stack shuffle for 5-argument calls.

## `sources/bpf-next/arch/arm/xen/mm.c`
- Provides Xen-aware DMA cache maintenance and SWIOTLB decisions for ARM guests, including page-by-page `GNTTABOP_cache_flush` hypercalls and late SWIOTLB init when Xen requires it.
- Important symbols are `xen_dma_sync_for_cpu`, `xen_dma_sync_for_device`, `xen_arch_need_swiotlb`, and `xen_mm_init`. Dependencies include Xen grant-table ops, DMA mapping helpers, and SWIOTLB; main risks are cache-coherency correctness, especially when foreign pages or non-coherent devices are involved.

## `sources/bpf-next/arch/arm/xen/p2m.c`
- Implements ARM Xen PFN<->MFN bookkeeping with an rbtree-backed `phys_to_mach` map, plus foreign grant mapping/unmapping updates.
- Key functions are `__pfn_to_mfn`, `__set_phys_to_machine_multi`, `set_foreign_p2m_mapping`, and `clear_foreign_p2m_mapping`. Integration role is central for foreign-memory and grant mappings; risks are synchronization correctness under `p2m_lock`, overlap handling in the rbtree, and cleanup behavior when partial grant-map setup fails.

## `sources/bpf-next/arch/arm64/Kbuild`
- Top-level ARM64 subdirectory build manifest: always builds `kernel/`, `mm/`, `net/`; conditionally includes `kvm/`, `xen/`, `hyperv/`, and `crypto/`; also disables branch profiling in subdirs when `CONFIG_TRACE_BRANCH_PROFILING`.
- Integration is purely build-system routing, but the `DISABLE_BRANCH_PROFILING` flag is noteworthy because it affects noinstr safety across ARM64 code generation.

## `sources/bpf-next/arch/arm64/Kconfig`
- Massive ARM64 architecture Kconfig root defining the base `ARM64` platform, selected generic capabilities, page-size/VA/PA choices, compat mode, virtualization/Xen, security hardening, errata workarounds, architectural extensions, and boot/power options.
- Important study areas visible here are: `ARCH_SUPPORTS_UPROBES`, `KERNEL_MODE_NEON`, `COMPAT` and `COMPAT_VDSO`, `XEN`, the page-size/VA/PA choice interactions, and the long errata menu that gates runtime patching behavior. The main risk is configuration coupling: many features depend on toolchain probes, page-size choices, or hidden architecture assumptions, so changing one option can alter ABI, memory layout, or mitigation coverage.
