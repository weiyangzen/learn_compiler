## `sources/bpf-next/arch/x86/include/asm/extable_fixup_types.h`
Defines the packed bit layout for x86 exception-table fixup metadata: low bits encode fixup `EX_TYPE_*`, mid bits encode register/flag selectors, high 16 bits hold a signed immediate. It integrates with asm extable annotations such as `EX_TYPE_EFAULT_REG`; the main risk is that sign extension and field placement are subtle, especially `EX_DATA_IMM_MASK`/`EX_DATA_IMM()` and composite constants like `EX_TYPE_UCOPY_LEN*`.

## `sources/bpf-next/arch/x86/include/asm/fixmap.h`
Declares x86 fixmap layout and the `enum fixed_addresses` namespace for permanent and boot-time virtual mappings, plus `FIXADDR_*` size/start calculations and fixmap setters. It depends on paging/APIC/vsyscall config, feeds early boot mappings, kmap-local, APIC, GHES, and PCI MMCONFIG; study the config-gated enum ordering carefully because index stability directly affects virtual addresses.

## `sources/bpf-next/arch/x86/include/asm/floppy.h`
Provides x86-specific floppy DMA/PIO support, including hardware-vs-virtual DMA selection, I/O helpers with extra delay, IRQ hookup, and CMOS-based drive type queries. It integrates legacy ISA DMA, `vmalloc` fallback, and floppy interrupt flow; risks are global mutable PDMA state, 16MB/64KB DMA constraints, and mixed real/virtual DMA behavior hidden behind `fd_routine[]`.

## `sources/bpf-next/arch/x86/include/asm/fpu.h`
Tiny wrapper that includes the FPU API and defines `kernel_fpu_available()` as always true on x86. Its role is architectural normalization; there is little logic here beyond the assumption that kernel-side FPU support exists.

## `sources/bpf-next/arch/x86/include/asm/fpu/api.h`
Primary public FPU control API for kernel code: `kernel_fpu_begin/end`, `fpregs_lock*`, xfeature queries, trap helpers, boot/resume hooks, and KVM guest-fpstate operations. It depends on bottom-half/preemption semantics and `struct fpu`/`fpstate`; the biggest study point is context discipline, because misuse around preemption/softirq/user restore paths can corrupt live FPU state.

## `sources/bpf-next/arch/x86/include/asm/fpu/regset.h`
Declares regset activity/get/set hooks for ptrace/user-regset exposure of x87/FXSAVE/XSAVE/SSP state. It integrates FPU internals with generic `linux/regset.h`; most value is as ABI surface, so compatibility of exported regset handlers is the key concern.

## `sources/bpf-next/arch/x86/include/asm/fpu/sched.h`
Defines scheduling-time FPU save behavior via `switch_fpu()` and declares clone/drop/flush helpers. It ties task flags, CPU feature checks, lazy restore (`TIF_NEED_FPU_LOAD`), and tracing together; the critical detail is that only non-kthread, non-user-worker tasks with active FPU state are saved lazily, with `last_cpu` preserved for same-CPU fast restore.

## `sources/bpf-next/arch/x86/include/asm/fpu/signal.h`
Declares signal-frame conversion/allocation/restore helpers for x86 FPU state, including 32-bit compat layout handling. It sits on the user ABI boundary for signal delivery and `sigreturn`; risks center on frame sizing, compat structure differences, and correct PKRU/fpreg restore semantics.

## `sources/bpf-next/arch/x86/include/asm/fpu/types.h`
Core data-model header for x86 FPU/XSTATE: legacy `fregs_state`, `fxregs_state`, software emulation state, `enum xfeature`, per-component XSAVE structs, `fpstate`, `fpu`, guest FPU containers, and boot-time config structs. This is the structural ABI backbone for context switching, ptrace, signal handling, and KVM; study bitmask coverage, packed/aligned layout, and the “nothing after dynamic tail” rules on `fpstate`/`fpu`.

## `sources/bpf-next/arch/x86/include/asm/fpu/xcr.h`
Wraps `xgetbv`/`xsetbv` and names the XCR indices used for enabled/in-use xfeature masks. It is low-level CPU control plumbing for XSAVE-managed features; callers must gate `xfeatures_in_use()` on `X86_FEATURE_XGETBV1` and avoid writing invalid masks.

## `sources/bpf-next/arch/x86/include/asm/fpu/xstate.h`
Defines XSAVE layout constants and high-level feature masks for user, supervisor, dynamic, guest-only, independent, and signal-frame-related xstate handling. It integrates policy around what gets allocated, restored, or exposed, and declares helpers like `xsaves/xrstors`, `xfd_enable_feature`, and dynamic-size static key plumbing; risks are mask composition errors and misunderstanding which features are eager, lazy, guest-only, or independent.

## `sources/bpf-next/arch/x86/include/asm/frame.h`
Provides frame-pointer-aware stack-frame and encoded-`pt_regs` helpers for asm/C, with 32-bit and 64-bit variants. It directly supports unwind reliability and exception-stack discovery; the encoded frame-pointer trick is subtle and only valid after the correct register-save macro sequence.

## `sources/bpf-next/arch/x86/include/asm/fred.h`
Defines x86 FRED opcodes/macros, stack-frame structures, event-data accessors, and runtime hooks for FRED entry/return and RSP0 management. It integrates alternative exception delivery with `pt_regs`, KVM entry shims, and MSR updates; important risks are config bifurcation (`CONFIG_X86_FRED`) and keeping stack/frame layout consistent with assembly entry code.

## `sources/bpf-next/arch/x86/include/asm/fsgsbase.h`
Exposes task- and CPU-level FS/GS base read/write interfaces, plus direct `rdfsbase/rdgsbase/wrfsbase/wrgsbase` instructions on x86_64. It bridges ptrace/task state and fast CPU register access, falling back to MSRs when `X86_FEATURE_FSGSBASE` is absent; main study point is current-vs-inactive GS handling and the distinction between task state and hardware state.

## `sources/bpf-next/arch/x86/include/asm/ftrace.h`
x86 ftrace integration header: defines mcount/fentry constants, symbol adjustment around IBT `ENDBR`, register extraction helpers for dynamic ftrace with args, direct-call tagging, and syscall symbol-name matching. It couples tracing trampolines with `pt_regs`, IBT, and syscall naming conventions; subtle risk areas are mixed configs (`FUNCTION_TRACER`, `DYNAMIC_FTRACE`, `HAVE_DYNAMIC_FTRACE_WITH_ARGS`) and instruction-pointer adjustments.

## `sources/bpf-next/arch/x86/include/asm/futex.h`
Implements x86 futex atomic ops against user memory via inline asm, exception-table fixups, and scoped user access. It is ABI-critical synchronization code using `cmpxchg`, `xadd`, and fault recovery; the key risk is correctness under user faults, since every asm path must map `#PF` to `-EFAULT` without leaving partial state.

## `sources/bpf-next/arch/x86/include/asm/gart.h`
Declares AMD64 GART/IOMMU setup state, register bits, and helpers for sizing/enabling aperture translation and validating apertures against e820 RAM. It integrates early IOMMU/GART bring-up with PCI config space; main risks are platform-specific legacy assumptions and aperture validity checks that prevent overlapping real RAM.

## `sources/bpf-next/arch/x86/include/asm/genapic.h`
Thin compatibility include that simply re-exports `<asm/apic.h>`. Its role is naming continuity; no independent logic is present.

## `sources/bpf-next/arch/x86/include/asm/geode.h`
Provides CPU identification helpers for AMD/NSC Geode GX/LX parts. It integrates boot CPU metadata with Geode-specific driver/platform checks; low risk, but model/vendor matching is exact and intentionally narrow.

## `sources/bpf-next/arch/x86/include/asm/gsseg.h`
Implements GS selector loading helpers, including LKGS-based fast path with exception-table zeroing and paravirt hook installation. It connects x86_64 segment-load behavior, local IRQ save/restore fallback, and paravirt CPU ops; study the LKGS fault-tolerant inline asm and config split between native and paravirt paths.

## `sources/bpf-next/arch/x86/include/asm/hardirq.h`
Defines per-CPU IRQ statistics structure `irq_cpustat_t`, softirq pending storage, and KVM mitigation helpers. It is central bookkeeping for interrupt/NMI/APIC/KVM vector accounting; config-gated layout means consumers must not assume fields exist across builds.

## `sources/bpf-next/arch/x86/include/asm/highmem.h`
Defines x86 highmem/pkmap address math and post-map/unmap hooks for local kmap mappings. It links highmem with fixmap, TLB flushing, and lazy MMU mode; the main study point is how boot-time temp fixmaps and permanent pkmap/vmalloc regions share top-of-address-space layout.

## `sources/bpf-next/arch/x86/include/asm/hpet.h`
Declares HPET register offsets/bitfields, global state, and optional RTC-emulation interfaces. It is the architectural contract for HPET timer/MMIO use and MSI/RTC emulation; risks are config-dependent stubs and the requirement that callers respect period/counter-size constraints from the hardware spec.

## `sources/bpf-next/arch/x86/include/asm/hugetlb.h`
Minimal x86 hugetlb hook: huge pages are supported when CPU has `X86_FEATURE_PSE`. Integration is through generic hugetlb code; no extra policy beyond the CPU capability check.

## `sources/bpf-next/arch/x86/include/asm/hw_breakpoint.h`
Defines x86 hardware-breakpoint encoding (`len`, `type`, DR7 helpers), arch breakpoint descriptor, and PMU-facing install/uninstall APIs. It bridges ptrace/perf generic breakpoint machinery to DR register semantics; key risks are exact DR7 encoding/decoding and architecture-specific length support differences, especially 8-byte breakpoints on x86_64 only.

## `sources/bpf-next/arch/x86/include/asm/hw_irq.h`
Declares x86 IRQ allocation metadata (`irq_alloc_info`, `irq_cfg`), vector lock helpers, error counters, vector tables, and related IRQ-domain plumbing. It ties APIC/IOAPIC/MSI allocation to per-vector dispatch; study the config-dependent hierarchy support and sentinel values like `VECTOR_UNUSED`/`VECTOR_SHUTDOWN`.

## `sources/bpf-next/arch/x86/include/asm/hyperv_timer.h`
Defines `hv_get_raw_timer()` as `rdtsc_ordered()`. It is a trivial Hyper-V-facing timer abstraction with no independent policy.

## `sources/bpf-next/arch/x86/include/asm/hypervisor.h`
Defines x86 hypervisor type enum and, when guest support is enabled, the `hypervisor_x86` descriptor used for detection and init/runtime callbacks. It coordinates KVM/VMware/Xen/Hyper-V/Jailhouse/ACRN/bhyve platform setup; study the config split because the non-guest build collapses behavior to “native only”.

## `sources/bpf-next/arch/x86/include/asm/i8259.h`
Defines legacy PIC register constants, cached masks, slow I/O helpers with explicit delays, and the `legacy_pic` operations table. It supports old PIC routing/probing/masking in tandem with IRQ core code; the key risk is that timing and masking behavior are hardware-sensitive and serialized via `i8259A_lock`.

## `sources/bpf-next/arch/x86/include/asm/ia32.h`
Provides 32-bit compat user ABI structures (`ucontext_ia32`, x86 `stat64`) and runtime enable/disable helpers for IA32 emulation. It sits on the x86_64 compat ABI boundary; the study point is that `ia32_enabled()` is runtime mutable when emulation exists, and `stat64` layout is intentionally glibc-compatible and tightly packed.

## `sources/bpf-next/arch/x86/include/asm/ibt.h`
Defines kernel IBT enablement rules, ENDBR helpers/macros, seal suppression metadata, ENDBR generation/recognition helpers, and save/restore hooks. It integrates compiler support, objtool sealing, and runtime instruction inspection; risks are build-mode sensitivity (`__DISABLE_EXPORTS`) and needing exact ENDBR/NOP poison identification.

## `sources/bpf-next/arch/x86/include/asm/idtentry.h`
Major entry-point macro framework for x86 exceptions, IRQs, sysvecs, FRED shims, and assembly stub emission, ending with the full declaration list of actual vectors. It binds low-level entry assembly to C handlers, irqentry bookkeeping, KVM mitigation hooks, interrupt-stack switching, and config-specific trap variants; this file is central to control flow, and the main study task is understanding which macro family adds which prologue/epilogue semantics.

## `sources/bpf-next/arch/x86/include/asm/imr.h`
Defines Intel Quark isolated-memory-region masks, constants, and add/remove APIs. It is a small platform-specific protection interface; the main caveat is that access masks intentionally mirror firmware/hardware definitions, including reserved-bit-inclusive “access all” values.

## `sources/bpf-next/arch/x86/include/asm/inat.h`
Defines the x86 instruction-attribute encoding scheme, prefix/group/immediate constants, lookup APIs, and inline query helpers used by the instruction decoder. It is foundational for decoding and instrumentation subsystems; study the packed bitfield protocol rather than raw masks, because comments explicitly warn that internal bit assignments are unstable.

## `sources/bpf-next/arch/x86/include/asm/inat_types.h`
Defines the small scalar types used by the instruction-attribute/decoder subsystem: `insn_attr_t`, `insn_byte_t`, `insn_value_t`. Pure type glue, but it is shared across decoding headers and should remain ABI-stable within that subsystem.

## `sources/bpf-next/arch/x86/include/asm/init.h`
Declares `x86_mapping_info` and early identity-mapping build/free routines for kernel page tables. It is early-boot MMU construction plumbing; the important study point is the callback-driven allocator/free model and flags controlling large-page/direct-map behavior.

## `sources/bpf-next/arch/x86/include/asm/insn-eval.h`
Declares kernel-side instruction-evaluation helpers for decoding memory references, register operands, code-segment parameters, fetch/decode from user context, MMIO classification, and NOP detection. It sits above raw decoding and below emulation/trap handlers; risks lie in user-memory fetch and register/segment interpretation correctness.

## `sources/bpf-next/arch/x86/include/asm/insn.h`
Defines the in-memory representation of a decoded x86 instruction, endian-aware field accessors, many prefix/modrm/vex helpers, and the main decode API. It is the core decoder data structure used by kprobes/emulation/etc.; study the lazy “got” fields, field-offset helpers, and special predicates like `insn_masking_exception()`.

## `sources/bpf-next/arch/x86/include/asm/inst.h`
Assembler-only macros for generating byte encodings for instructions unsupported by older binutils, including register-number extraction, REX prefix generation, and MODRM emission. Its integration role is build-time encoding portability; the risk is silent misuse with invalid register names or width mismatches.

## `sources/bpf-next/arch/x86/include/asm/intel-family.h`
Catalogs Intel CPU family/model identifiers and higher-level type/native-ID enums used in CPU matching logic. It is reference data for feature quirks and model dispatch; maintainers must preserve naming/sorting conventions because other code likely relies on these symbolic IDs.

## `sources/bpf-next/arch/x86/include/asm/intel-mid.h`
Declares Intel MID platform PCI power-management hooks and power-off support. It integrates Intel MID-specific platform code with generic PCI PM; low logic here, but the exported interfaces are platform-specific.

## `sources/bpf-next/arch/x86/include/asm/intel_ds.h`
Defines Intel Debug Store/PEBS buffer sizing, threshold constants, and the `debug_store` memory layout plus per-CPU instance declaration. It is performance-monitoring state plumbing; the structural layout is important because hardware writes directly into these buffers.

## `sources/bpf-next/arch/x86/include/asm/intel_pt.h`
Defines Intel Processor Trace capability indices and the small public interface used by perf/PMU code to validate PT features or identify PT events. It is mostly a config-gated facade; the main study point is the stable capability enum mapping.

## `sources/bpf-next/arch/x86/include/asm/intel_punit_ipc.h`
Defines Intel P-Unit IPC command namespaces, command codes, error codes, and the `intel_punit_ipc_command()` API with a stub when disabled. It is firmware/platform-control plumbing; callers must treat command values as protocol constants and handle `-ENODEV` when the subsystem is absent.

## `sources/bpf-next/arch/x86/include/asm/intel_telemetry.h`
Declares Intel SoC telemetry enums, event-log/config structures, platform configuration container, core ops vtable, and public telemetry helper APIs. It integrates platform telemetry backends with a shared consumer-facing interface; risks are shared mutable platform state and firmware/platform-specific meaning of event IDs and verbosity.

## `sources/bpf-next/arch/x86/include/asm/invpcid.h`
Wraps the `invpcid` instruction and exposes type-specific helpers for per-address, per-PCID, and global/non-global TLB invalidation. This is critical MMU/TLB control code; the memory clobber is intentional and important, and callers must pick the correct invalidation scope.

## `sources/bpf-next/arch/x86/include/asm/io.h`
Large x86 I/O and MMIO primitive header: typed MMIO loads/stores, physical/virtual translation helpers, `ioremap*` APIs, port I/O/string I/O, I/O delay hooks, PAT/MTRR memtype helpers, and specialized submission helpers like `iosubmit_cmds512()`. It is the architectural backbone for driver I/O on x86; study relaxed vs ordered accessors, config-dependent guest string-I/O unrolling, and the distinction between CPU physical addresses and DMA/bus mappings.

## `sources/bpf-next/arch/x86/include/asm/io_apic.h`
Defines IO-APIC register/route-entry layouts plus the public API for IO-APIC discovery, mapping, save/restore, GSI-to-IRQ mapping, and setup/teardown. It integrates APIC, MP tables, IRQ domains, and PCI interrupt routing; risks are many config stubs and the packed route-entry union, which must match hardware precisely.

## `sources/bpf-next/arch/x86/include/asm/io_bitmap.h`
Defines per-task I/O-permission bitmap state and helpers for sharing, exit cleanup, and TSS bitmap update/invalidation. It links thread I/O permissions to the CPU TSS and optional paravirt override hooks; the invalidation strategy depends on moving `io_bitmap_base` outside the TSS limit.

## `sources/bpf-next/arch/x86/include/asm/iomap.h`
Declares local PFN iomap creation and WC mapping support, plus iomap teardown. It is small MMIO mapping infrastructure used by higher-level iomap paths; main interest is explicit page-protection selection.

## `sources/bpf-next/arch/x86/include/asm/iommu.h`
Declares global x86 IOMMU policy knobs and provides `arch_rmrr_sanity_check()` for validating reserved-memory regions against e820 types. It bridges ACPI DMAR data with x86 firmware memory maps; the key risk is firmware correctness, which this code explicitly diagnoses as `FW_BUG`.

## `sources/bpf-next/arch/x86/include/asm/iosf_mbi.h`
Defines Intel IOSF mailbox offsets/opcodes/unit IDs and the full public mailbox/P-Unit/PMIC arbitration API, with warning stubs when disabled. It integrates fabric register access with PMIC bus coordination and notifier chains; study the sleeping vs atomic access split carefully because some APIs lock mutexes while raw read/write paths are spinlock-based.

## `sources/bpf-next/arch/x86/include/asm/irq.h`
Declares core x86 IRQ entry integration points, canonicalization (`irq 2 -> 9`), irqstack init, backtrace triggering, platform IPI callback, and generic IRQ dispatch hooks. It is a small but central bridge between low-level vector entry and generic IRQ handling.

## `sources/bpf-next/arch/x86/include/asm/irq_remapping.h`
Defines IRQ-remapping capabilities, posted-interrupt metadata for AMD/Intel, and the global IRQ-remap control API plus posted-MSI support helpers. It integrates vector domains, IOAPIC/MSI allocation, IOMMU interrupt remapping, and posted interrupt delivery; config stubs make behavior collapse to no-op/`-ENODEV` when unavailable.

## `sources/bpf-next/arch/x86/include/asm/irq_stack.h`
Implements x86_64 interrupt-stack switching macros and conditional wrappers for sysvec/IRQ/softirq execution, with simpler 32-bit direct execution fallbacks. It is performance- and unwind-critical entry code glue; the inline asm constraints and saved-top-of-stack convention are the important study points.

## `sources/bpf-next/arch/x86/include/asm/irq_vectors.h`
Defines the x86 IDT/vector layout, reserved system vectors, device interrupt ranges, and `NR_IRQS` sizing rules. This is the numbering contract for APIC/IRQ code; study the fixed vector assignments because many headers in this group reference them symbolically.

## `sources/bpf-next/arch/x86/include/asm/irq_work.h`
Provides the arch predicate for whether irq_work can use an interrupt, based on local APIC support. Small integration hook with generic irq_work; no deeper logic here.

## `sources/bpf-next/arch/x86/include/asm/irqdomain.h`
Declares x86 IRQ-domain helpers and types for vector domains, IOAPIC domains, and default PCI MSI domains. It connects generic Linux irqdomain infrastructure to x86 APIC/IOAPIC/MSI allocation policy; study the separate domain types (`LEGACY`, `STRICT`, `DYNAMIC`) and default-domain creation paths.

## `sources/bpf-next/arch/x86/include/asm/irqflags.h`
Defines native interrupt flag save/restore, CLI/STI/HLT helpers, and the paravirt/non-paravirt arch-local IRQ operations. It is foundational low-level control code; the important study note is how saved flags drive restore semantics and how idle paths clear CPU buffers before halting.

## `sources/bpf-next/arch/x86/include/asm/ist.h`
Minimal header exposing `struct ist_info` from UAPI plus its external instance. It is a simple ABI bridge for Intel SpeedStep Technology data.

## `sources/bpf-next/arch/x86/include/asm/jailhouse_para.h`
Declares `jailhouse_paravirt()` when `CONFIG_JAILHOUSE_GUEST` is enabled and otherwise returns false inline. This is a tiny platform-detection hook.

## `sources/bpf-next/arch/x86/include/asm/jump_label.h`
Implements x86 static-branch assembly emission and jump-table entry format, plus `arch_static_branch*()` helpers and jump-entry sizing. It ties compiler asm-goto, runtime patching, and objtool/jump-label metadata together; the study focus is the exact nop/jmp encoding strategy under `CONFIG_HAVE_JUMP_LABEL_HACK`.

## `sources/bpf-next/arch/x86/include/asm/kasan.h`
Defines x86 KASAN shadow geometry and early/init/population hooks. It connects generic KASAN instrumentation to x86 virtual-address layout; the key constants are `KASAN_SHADOW_START/END`, derived from the kernel virtual mask shift.

## `sources/bpf-next/arch/x86/include/asm/kaslr.h`
Declares KASLR random sourcing plus memory/trampoline randomization hooks, with stubs when memory randomization is disabled. It is a small entry point into address-space randomization logic.

## `sources/bpf-next/arch/x86/include/asm/kbdleds.h`
Defines the default keyboard LED state based on BIOS boot params, notably mapping NumLock from `boot_params.kbd_status`. It is a tiny boot-ABI integration helper.

## `sources/bpf-next/arch/x86/include/asm/kdebug.h`
Declares die/oops reporting enums and APIs for register/stack dumps and oops lifecycle management. It is central diagnostic infrastructure for traps/faults; the enum values and show-regs modes define how exception paths communicate failure context.

## `sources/bpf-next/arch/x86/include/asm/kexec-bzimage64.h`
Exports the `kexec_bzImage64_ops` file-loader interface. Pure declaration, but ABI-relevant for kexec-file loading on x86_64.

## `sources/bpf-next/arch/x86/include/asm/kexec.h`
Defines x86 kexec constants, control-page limits, crash register capture, relocation entrypoint signatures, arch-specific `kimage_arch` page-table bookkeeping, and various x86_64 kexec/crash hooks. It is the main x86 kexec ABI/control header; study `crash_setup_regs()`, physical memory limits, and the exact struct/order contracts shared with relocation and purgatory assembly.

## `sources/bpf-next/arch/x86/include/asm/kfence.h`
Provides x86 KFENCE pool setup forcing 4K mappings and page protection toggling via direct PTE edits plus best-effort TLB flushing. It integrates sanitizer guard pages with low-level page-table management; risks are direct PTE manipulation, L1TF-safe not-present encoding, and intentionally incomplete cross-CPU TLB invalidation.

## `sources/bpf-next/arch/x86/include/asm/kgdb.h`
Defines the x86 KGDB register numbering/packet sizes and exposes breakpoint and low-level trap APIs. It is the architectural glue between GDB remote protocol expectations and `pt_regs`; key study point is that GDB register order intentionally differs from Linux’s internal register layout.

## `sources/bpf-next/arch/x86/include/asm/kmsan.h`
Implements x86-specific KMSAN metadata lookup for CPU entry area and uninstrumented physical/virtual address validity helpers. It is hot-path sanitizer support, so functions are inline and avoid recursive instrumentation; the notable risk is preemption handling around `pfn_valid()` to avoid KMSAN-induced recursion.

## `sources/bpf-next/arch/x86/include/asm/kprobes.h`
Defines x86 kprobes architecture support types, optprobe template symbols, per-CPU control block, copied-instruction metadata, and key handlers. It integrates the instruction decoder, text patching, and trap handling; study boostable instruction handling and optimized-detour size limits, since those directly constrain probe safety.

## `sources/bpf-next/arch/x86/include/asm/kvm-x86-ops.h`
Macro list of KVM x86 backend operations used to generate static calls and update tables for VMX/SVM-like implementations. It is effectively an interface manifest for the x86 KVM backend; study optional vs required vs optional-return-0 entries, because that encodes backend obligations and default semantics.

## `sources/bpf-next/arch/x86/include/asm/kvm-x86-pmu-ops.h`
Companion macro manifest for KVM x86 PMU backend operations. Its integration role is the same static-call generation pattern as the main KVM ops list, but focused on PMU emulation and mediated PMU flow; the main study point is which callbacks are optional (`deliver_pmi`, `cleanup`, `reset`) versus required.
