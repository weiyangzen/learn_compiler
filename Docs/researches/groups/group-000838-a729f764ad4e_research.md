## `sources/bpf-next/arch/powerpc/net/bpf_jit_comp32.c`
Purpose: 32-bit PowerPC eBPF JIT backend. It maps eBPF registers to PPC32 pairs/single GPRs, builds prologue/epilogue, lowers helpers/tail calls, and translates the main eBPF opcode set into emitted PPC instructions.

Important symbols/configuration: `bpf_jit_init_reg_mapping()` defines a split 64-bit-on-32-bit register model; `BPF_PPC_STACKFRAME(ctx)` and `bpf_jit_stack_offsetof()` encode frame/save layout; `bpf_has_stack_frame()` and `bpf_jit_realloc_regs()` drive save/restore and volatile/non-volatile reuse; `prepare_for_fsession_fentry()` and `store_func_meta()` support fentry/session metadata; `bpf_jit_emit_func_call_rel()` chooses direct `BL` vs loaded address call; `bpf_jit_emit_tail_call()` implements bounds/count/prog lookup; `bpf_jit_build_body()` is the main opcode selector.

Dependencies/integration: relies heavily on `bpf_jit.h` helpers/macros (`EMIT`, `PPC_LI32`, branch helpers, seen-register tracking), kernel BPF types (`struct bpf_prog`, `struct bpf_array`, `struct bpf_insn`), and verifier metadata like `fp->aux->verifier_zext`. It is the arch-specific lowering stage called after generic verifier/JIT setup.

Risks: many 64-bit eBPF ops are synthesized from 32-bit halves, so carry/sign/zero-extension paths are delicate; several operations deliberately return `-EOPNOTSUPP` (`BPF_ALU64 DIV/MOD X`, 64-bit atomics), so feature coverage is partial; probe-memory and atomic paths depend on correct extable/fixup emission; prologue/tail-call logic assumes exact stack offsets and saved register accounting.

Study notes: read it in phases: register map and frame rules first, then prologue/epilogue, then helper/tail-call emission, then `bpf_jit_build_body()` by opcode family. Watch the `verifier_zext` fast paths and the distinction between 32-bit ALU class cleanup and true 64-bit register-pair semantics.

## `sources/bpf-next/arch/powerpc/net/bpf_jit_comp64.c`
Purpose: 64-bit PowerPC eBPF JIT backend. It emits PPC64 code for eBPF programs, including standard programs, subprograms, exception-boundary/callback paths, arena/probe memory access, and speculation barriers.

Important symbols/configuration: `bpf_jit_init_reg_mapping()` maps eBPF registers onto native 64-bit GPRs; `bpf_has_stack_frame()`, `bpf_jit_stack_local()`, `bpf_jit_stack_offsetof()`, and `bpf_jit_stack_size()` encode normal/redzone/exception stack layouts; `emit_fp_priv_stack()` supports private per-cpu BPF stacks; `bpf_jit_emit_func_call_rel()` contains ABI- and PCREL-sensitive call lowering; `prepare_for_kfunc_call()` enforces PowerPC ABI sign/zero extension from BTF models; `bpf_jit_emit_tail_call()` implements tail-call state threading across main/subprogs; `bpf_jit_emit_atomic_ops()`, `emit_atomic_ld_st()`, and probe-mem helpers cover newer memory op families; `bpf_jit_bypass_spec_v1/v4()` and `bpf_stf_barrier` handle speculation mitigations.

Dependencies/integration: depends on `bpf_jit.h`, PPC ABI/config macros (`CONFIG_PPC_KERNEL_PCREL`, ELFv1/v2, SMP, STF barrier type), PACA/per-cpu fields, exception callback state in `codegen_context`, and verifier/BTF metadata. It is integrated as the PPC64 lowering backend and also exposes `arch_bpf_stack_walk()`.

Risks: many paths are config- and ABI-dependent, especially helper call emission and tail-call prologue skipping; exception-boundary/callback frame reuse is subtle and easy to break; arena/probe-mem ops require correct extable entries and temporary register discipline; speculation barrier emission changes control flow and can force `SEEN_FUNC`; some atomics and encodings are rejected or specialized, so behavior coverage depends on opcode and width.

Study notes: separate “ordinary JIT” from the advanced features: exception boundary/callback, arena/probe memory, and speculation barriers. The 64-bit backend is structurally simpler than PPC32 for arithmetic, but more complex in ABI, security-mitigation, and memory-access handling.

## `sources/bpf-next/arch/powerpc/perf/8xx-pmu.c`
Purpose: minimal PMU driver for PPC 8xx, exposing cycles, instructions, and ITLB/DTLB miss counters to perf.

Important symbols/configuration: `event_type()` maps perf generic/cache types to four local IDs; `get_insn_ctr()` composes an instruction count from `instruction_counter` and `SPRN_COUNTA`; `mpc8xx_pmu_add()/read()/del()` manage reference-counted enablement and snapshot/delta accounting; `init_mpc8xx_pmu()` initializes SPRs and registers the PMU early.

Dependencies/integration: uses global counters supplied elsewhere (`itlb_miss_counter`, `dtlb_miss_counter`, `instruction_counter`), SPR accessors, and text patching hooks (`patch__itlbmiss_*`, `patch__dtlbmiss_*`) to divert miss handlers into perf-aware counting paths. Registered as `"cpu"` raw PMU via `early_initcall`.

Risks: instruction counting is stitched together from split state and depends on retrying for consistency; ITLB/DTLB counting mutates live code through patch sites, so correctness depends on patch targets and refcount transitions; unsupported raw events return `-EOPNOTSUPP`, so interface surface is intentionally narrow.

Study notes: this file is self-contained and much simpler than Book3S/FSL PMUs. The interesting bit is that TLB miss “counters” are really software counters enabled by branch patching, not native PMCs.

## `sources/bpf-next/arch/powerpc/perf/Makefile`
Purpose: build selection for the PowerPC perf subsystem.

Important symbols/configuration: common objects are always included (`callchain.o`, arch-width `callchain_$(BITS).o`, `perf_regs.o`); `CONFIG_PPC_PERF_CTRS` selects Book3S PMU core plus width-specific PMU backends; `CONFIG_FSL_EMB_PERF_EVENT*`, `CONFIG_HV_PERF_CTRS`, `CONFIG_VPA_PMU`, `CONFIG_KVM_BOOK3S_HV_PMU`, and `CONFIG_PPC_8xx` gate other PMU families; `obj64-y`/`obj32-y` are folded into `obj-$(CONFIG_PPC64/PPC32)`.

Dependencies/integration: this is the topology map tying generic perf infrastructure to CPU-family-specific drivers and assembly helpers like `bhrb.o`.

Risks: configuration-driven object selection means missing Kconfig combinations can silently omit PMU support; width split matters because several implementations assume 32-bit or 64-bit SPR/MMCR semantics.

Study notes: use this file first to understand which PMU sources are mutually exclusive, shared, or architecture-width-specific.

## `sources/bpf-next/arch/powerpc/perf/bhrb.S`
Purpose: assembly helper to read Branch History Rolling Buffer entries.

Important symbols/configuration: `_GLOBAL(read_bhrb)` bounds-checks entry index `r3`, indexes into `bhrb_table`, then branches into a jump table; `MFBHRB_TABLE{1,2,4,8,16,32}` macros expand 32 `PPC_MFBHRBE(R3,n); blr` stubs; invalid indices return `0`.

Dependencies/integration: consumed by higher-level perf code (`core-book3s.c`) to read raw BHRB entries one at a time. Assumes POWER8-style 32-entry implementation despite instruction support for more.

Risks: the helper hardcodes 32 entries and returns zero as a terminal/invalid marker, so callers must interpret zero carefully; any hardware with more entries would need table growth.

Study notes: this is a dispatch-table micro-optimization to avoid a switch or loop around an immediate-only instruction form.

## `sources/bpf-next/arch/powerpc/perf/callchain.c`
Purpose: shared PowerPC perf callchain collection for kernel and user entry points.

Important symbols/configuration: `valid_next_sp()` validates frame progression across normal and interrupt stacks; `perf_callchain_kernel()` walks kernel frames, detects interrupt frames via `STACK_FRAME_REGS_MARKER`, and restarts context when crossing them; `perf_callchain_user()` selects 32-bit or 64-bit user walkers.

Dependencies/integration: depends on stack validation helpers, `struct pt_regs`, perf callchain storage APIs, and the per-width implementations declared in `callchain.h`.

Risks: stack walking is conservative and intentionally stores `0` for ambiguous first frames rather than deleting them; kernel interrupt-frame detection is layout-sensitive.

Study notes: this file is the control-plane wrapper; the real user-stack decoding lives in `callchain_32.c` and `callchain_64.c`.

## `sources/bpf-next/arch/powerpc/perf/callchain.h`
Purpose: shared declarations and small helpers for user callchain walking.

Important symbols/configuration: prototypes for `perf_callchain_user_64()` and `_32()`; `invalid_user_sp()` enforces width-specific alignment/top-of-stack constraints; `__read_user_stack()` performs safe aligned nofault user reads and explicitly avoids page-table walking fallback.

Dependencies/integration: used by both width-specific user callchain files and the common dispatcher.

Risks: `invalid_user_sp()` uses simple top/alignment filtering, so nonstandard but valid-looking user stacks still depend on later reads/signal-frame checks; nofault reads mean partial/unmapped frames terminate the walk immediately.

Study notes: this header encodes the basic safety policy for user stack access on interrupt context.

## `sources/bpf-next/arch/powerpc/perf/callchain_32.c`
Purpose: 32-bit user-space callchain walker, including signal-frame unwinding.

Important symbols/configuration: local compatibility typedefs smooth PPC32-on-PPC64 differences; `signal_frame_32` and `rt_signal_frame_32` model non-RT and RT signal stacks; `is_*sigreturn_32_address()` and `sane_*_32_frame()` validate trampoline/frame pairs; `signal_frame_32_regs()` resolves saved register blocks; `perf_callchain_user_32()` walks frame pointers, restarts from saved user registers when a signal frame is found.

Dependencies/integration: uses `__read_user_stack()` from `callchain.h`, VDSO symbol helpers, task MM/VDSO state, and PowerPC register index constants like `PT_NIP`, `PT_LNK`, `PT_R1`.

Risks: signal-frame recognition is heuristic and layout-sensitive; alternate signal stack transitions are handled via unsigned frame-size comparisons, which is subtle but intentional; failed nofault reads abort the entire walk.

Study notes: the main value here is the signal trampoline handling. Normal frame walking is straightforward; signal recovery is the architecture-specific complexity.

## `sources/bpf-next/arch/powerpc/perf/callchain_64.c`
Purpose: 64-bit user-space callchain walker with signal-frame unwinding.

Important symbols/configuration: `signal_frame_64` models the shared RT/non-RT 64-bit signal frame; `is_sigreturn_64_address()` checks in-frame trampolines and VDSO `sigtramp_rt64`; `sane_signal_64_frame()` validates `pinfo`/`puc` self-pointers; `perf_callchain_user_64()` walks stack frames and restarts from `uc.uc_mcontext.gp_regs` when a signal frame is recognized.

Dependencies/integration: same perf/user-read infrastructure as the 32-bit walker, but with 64-bit `ucontext`/`sigcontext` layout and VDSO64 helpers.

Risks: correct unwinding depends on exact signal-frame layout and VDSO symbol placement; the walker assumes conventional frame-chain structure (`fp[0]` next SP, `fp[2]` saved IP).

Study notes: compared with the 32-bit version, the 64-bit path is simpler because RT and non-RT share one frame shape.

## `sources/bpf-next/arch/powerpc/perf/core-book3s.c`
Purpose: main PowerPC Book3S perf PMU implementation. It owns event scheduling, MMCR/PMC programming, interrupt handling, BHRB support, EBB support, limited-counter workarounds, sysfs registration, and PMU-family dispatch/registration.

Important symbols/configuration: `struct cpu_hw_events` is the central per-CPU state bundle; `ppmu` is the active backend descriptor; `freeze_events_kernel` picks `MMCR0_FCS` vs `MMCR0_FCHV`; helper layers include PMC read/write, constraint solving (`power_check_constraints()`), exclude consistency (`check_excludes()`), limited-counter freeze/thaw logic, EBB helpers (`is_ebb_event()`, `ebb_switch_*()`), BHRB helpers (`power_pmu_bhrb_*()`), and PMAO workaround handling. Core perf hooks are `power_pmu_event_init/add/del/start/stop/read`, transaction hooks, and PMI path `perf_event_interrupt()` / `record_and_restart()`.

Dependencies/integration: depends on a `struct power_pmu` backend supplied by family-specific init code, MMCR/MMCRA/SIER/SIAR/SDAR SPRs, perf core transaction/group APIs, task/thread saved PMU state, BHRB assembly helper, and many PPC64-only feature flags. It registers the `"cpu"` PMU and selects a backend via `init_ppc64_pmu()` or explicit `register_power_pmu()`.

Risks: this is highly stateful code with many arch- and CPU-feature-dependent branches; limited-PMC behavior, EBB context switching, BHRB leakage avoidance, and PMI pending/overflow edge cases are all delicate; constraint solving backtracks across alternative event codes and group masks, so backend correctness is critical; some fields in `pt_regs` are intentionally overloaded during PMI handling.

Study notes: treat this file as three layers: generic perf lifecycle, PMU scheduling/programming, and sampling/interrupt plumbing. The backend `power_pmu` contract is essential for understanding how family-specific files plug in.

## `sources/bpf-next/arch/powerpc/perf/core-fsl-emb.c`
Purpose: perf PMU core for Freescale embedded PMUs (e500/e6500 family style PMRs).

Important symbols/configuration: `struct cpu_hw_events` tracks one event per hardware counter slot; `ppmu` is the active `struct fsl_emb_pmu`; PMR accessors `read_pmc()/write_pmc()/write_pmlca()/write_pmlcb()` abstract per-counter control; core hooks are `fsl_emb_pmu_event_init/add/del/start/stop/read`, with overflow handling in `record_and_restart()` and `perf_event_interrupt()`.

Dependencies/integration: expects a family-specific `fsl_emb_pmu` descriptor providing counter counts, event translation, generic/cache maps, and restricted-counter rules. It reserves PMU interrupt hardware through `reserve_pmc_hardware()` and registers the raw `"cpu"` PMU.

Risks: counters are 32-bit and overflow math is wrap-based; counter allocation is top-down to preserve restricted-capable slots, so event placement policy matters; reads/writes happen with PMU disabled to emulate safe reconfiguration; there is explicit TODO debt around migrating unrestricted events off restricted-capable counters.

Study notes: this is the embedded counterpart to `core-book3s.c`, but much smaller: no MMCR constraint solver, no BHRB/EBB, and fewer dynamic modes.

## `sources/bpf-next/arch/powerpc/perf/e500-pmu.c`
Purpose: family descriptor for e500/e500mc/e5500 PMUs layered on `core-fsl-emb.c`.

Important symbols/configuration: `e500_generic_events[]` and `e500_cache_events[][][]` define perf generic/cache translations; `num_events` defaults to 128 and expands to 256 for e500mc/e5500; `e500_xlate_event()` validates event IDs and permits threshold fields only for events `76..81`, marking them `FSL_EMB_EVENT_RESTRICTED`; `e500_pmu` sets `n_counter=4`, `n_restricted=2`.

Dependencies/integration: selected by `init_e500_pmu()` after checking `PVR_VER`, then registered through `register_fsl_emb_pmu()`.

Risks: threshold encoding is narrowly accepted and silently invalid for other events; generic cache mappings are approximate, especially LL and TLB interpretations, so perf semantics are not exact hardware taxonomy matches.

Study notes: most of the file is event taxonomy, not runtime logic. The restricted/threshold event handling is the key special case.

## `sources/bpf-next/arch/powerpc/perf/e6500-pmu.c`
Purpose: family descriptor for e6500 PMUs, also using `core-fsl-emb.c`.

Important symbols/configuration: `e6500_generic_events[]` and `e6500_cache_events[][][]` provide event mappings; `num_events=512`; `e6500_xlate_event()` rejects any threshold encoding and only checks range; `e6500_pmu` advertises `n_counter=6`, `n_restricted=0`.

Dependencies/integration: enabled by `init_e6500_pmu()` when `PVR_VER_E6500` matches, then passed to `register_fsl_emb_pmu()`.

Risks: no restricted-counter support means all policy lives in the shared allocator; cache-event coverage is still partial/approximate; threshold bits being universally invalid is a behavioral difference from e500 that callers must not assume away.

Study notes: this is mostly a data table plus family-identification shim. Compare it with `e500-pmu.c` to see what the shared FSL core abstracts away.

## `sources/bpf-next/arch/powerpc/perf/generic-compat-pmu.c`
Purpose: generic ISA v3 PMU descriptor for POWER systems that support architected PMU features but lack a more specific family driver.

Important symbols/configuration: the file defines architected event constants, alternative-event equivalence table (`generic_event_alternatives`), sysfs event/format attributes, generic/cache translation arrays, and `generic_compute_mmcr()` which delegates to ISA 2.07 helpers then forces `MMCR0_C56RUN` for PMC5/6 usage. `generic_compat_pmu` advertises `PPMU_HAS_SIER | PPMU_ARCH_207S`.

Dependencies/integration: built on `isa207-common.h` helpers for constraints/MMCR/alternatives/disable; registered via `register_power_pmu()` only when `CPU_FTR_ARCH_300` is present; also enables userspace EBB feature bit.

Risks: event coverage is intentionally limited to architected/common events; the backend assumes ISA v3.0+ semantics and does not try to emulate older ISA 2.07 gaps; sysfs exposure and generic event mappings are only as accurate as the architected aliases chosen here.

Study notes: this file is the fallback Book3S backend. It is useful for understanding the backend contract without the complexity of Power5/6/7/8/9/10-specific encodings.

## `sources/bpf-next/arch/powerpc/perf/hv-24x7-catalog.h`
Purpose: structure definitions for parsing the hypervisor 24x7 performance-event catalog binary format.

Important symbols/configuration: `HV_24X7_CATALOG_MAGIC` identifies page 0; `struct hv_24x7_catalog_page_0` describes page-granular offsets/lengths/counts for schema, event, group, and formula sections; `struct hv_24x7_event_data` describes one variable-length event record, including domain, group record offsets, flags, and trailing name/description blobs.

Dependencies/integration: uses packed big-endian fields and is meant for consumers of the 24x7 catalog format, likely paired with HV PMU code not shown here.

Risks: all lengths/offsets are external-data-driven and big-endian, so users must validate bounds/alignment before dereferencing `remainder[]`; comments note uncertain semantics for `version`, indicating spec interpretation may be incomplete.

Study notes: this is a binary schema header, not executable logic. The critical detail is that many offsets are page- or byte-based and not self-describing beyond comments.

## `sources/bpf-next/arch/powerpc/perf/hv-24x7-domains.h`
Purpose: declarative domain list for hypervisor 24x7 events.

Important symbols/configuration: repeated `DOMAIN(name, num, index_kind, is_physical)` entries define the supported domains and their numbering: physical chip/core plus several VCPU home/remote domains.

Dependencies/integration: intended for macro re-expansion by another compilation unit to generate enums, tables, or sysfs metadata.

Risks: this file is purely data-driven, so correctness depends on consumers using the same numbering and assumptions that catalog and hcall domains match.

Study notes: the important part is the macro contract, not the entries themselves. It is an X-macro source file.
