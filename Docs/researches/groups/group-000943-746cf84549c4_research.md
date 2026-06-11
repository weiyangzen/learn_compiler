## `sources/bpf-next/arch/x86/kvm/vmx/pmu_intel.c`
- Purpose: Intel VMX-side KVM PMU backend. It translates guest RDPMC/MSR accesses into `kvm_pmc` operations, manages fixed/general counters, handles LBR passthrough/emulation, and wires Intel-specific PMU hooks into `intel_pmu_ops`.
- Important symbols: `intel_rdpmc_ecx_to_pmc()` decodes architectural RDPMC `ECX`; `intel_pmu_get_msr()` / `intel_pmu_set_msr()` implement PMU MSR emulation; `intel_pmu_refresh()` derives PMU topology and masks from CPUID/perf capabilities; `intel_pmu_create_guest_lbr_event()` builds a pinned perf event for guest LBR save/restore; `vmx_passthrough_lbr_msrs()` toggles MSR interception based on live host ownership of LBR.
- Dependencies/config: heavily uses generic KVM PMU helpers from `pmu.h`, VMX state via `to_vmx(vcpu)`/`vmx_*`, perf core (`perf_event_create_kernel_counter()`, `perf_get_hw_event_config()`), guest CPUID helpers, and TDX guards (`is_td_vcpu()` disables unsupported paths).
- Integration role: this is the Intel implementation bound through `struct kvm_pmu_ops intel_pmu_ops`, so higher-level KVM PMU code dispatches here for Intel VMX guests and for mediated PMU load/put flows.
- Risks: many semantics depend on host perf capabilities and guest CPUID consistency; LBR passthrough has IRQ-disable windows and state races with host perf reclaim; MSR validation relies on reserved-bit masks built during refresh; TDX guests are intentionally excluded from LBR handling.
- Study notes: trace `intel_pmu_refresh()` first, then `intel_pmu_get_msr()/set_msr()`, then the LBR lifecycle (`*_is_enabled`, `*_create_guest_lbr_event`, `intel_pmu_handle_lbr_msrs_access`, `vmx_passthrough_lbr_msrs`) to understand capability discovery, steady-state emulation, and passthrough transitions.

## `sources/bpf-next/arch/x86/kvm/vmx/pmu_intel.h`
- Purpose: small Intel PMU header exposing perf-capability helpers and the per-vCPU LBR descriptor used by VMX PMU code.
- Important symbols: `vcpu_get_perf_capabilities()` gates on guest `X86_FEATURE_PDCM`; `fw_writes_is_enabled()` checks `PERF_CAP_FW_WRITES`; `struct lbr_desc` carries discovered LBR layout, backing `perf_event`, and whether LBR MSRs are currently passthrough.
- Dependencies/config: depends on guest CPUID feature helpers and kernel perf types. `extern struct x86_pmu_lbr vmx_lbr_caps` is provided elsewhere.
- Integration role: shared contract between VMX PMU code and VMX vCPU state; notably, `pmu_intel.c` stores `lbr_desc` inside VMX-private per-vCPU state.
- Risks: helpers return zero/false if the feature bit is absent, so call sites must treat “no capability” distinctly from “capability present but disabled”.
- Study notes: read this before `pmu_intel.c`; it explains why TDX/feature gating is so pervasive in the PMU implementation.

## `sources/bpf-next/arch/x86/kvm/vmx/posted_intr.c`
- Purpose: manages VMX posted-interrupt descriptors, wakeup handling for blocked vCPUs, and VT-d IRQ remapping affinity updates.
- Important symbols: `vmx_vcpu_pi_load()` rebinds PI destination/vector on vCPU load and removes the vCPU from prior wakeup lists; `vmx_vcpu_pi_put()` chooses wakeup-vector vs suppress-notifications behavior on schedule-out; `pi_enable_wakeup_handler()` links blocking vCPUs into per-CPU wakeup lists; `pi_wakeup_handler()` wakes listed vCPUs when `POSTED_INTR_WAKEUP_VECTOR` fires; `vmx_pi_update_irte()` installs/removes PI affinity for IRQfd-backed host IRQs.
- Dependencies/config: depends on APICv enablement, in-kernel LAPIC, VT-d posted-interrupt support, `struct pi_desc` helpers from `asm/posted_intr.h`, and TDX predicates for interrupt-blocking rules.
- Integration role: this is the scheduling/runtime glue that makes APICv posted interrupts usable both for running guests and for blocked guests that must be explicitly awakened.
- Risks: correctness depends on per-CPU list locking with IRQs disabled, atomic `pi_desc->control` updates, and migration-safe removal from a previous CPU’s wakeup list; misordering can lose wakeups or leave stale list entries.
- Study notes: follow the sched-in/sched-out pairing: `vmx_vcpu_pi_put()` -> wakeup list/`NV` change, then `vmx_vcpu_pi_load()` -> list removal/destination restore.

## `sources/bpf-next/arch/x86/kvm/vmx/posted_intr.h`
- Purpose: declarations and one helper for posted-interrupt support.
- Important symbols: exported APIs for PI load/put, wakeup handler init, IRTE update, and bypass startup; `pi_find_highest_vector()` scans `pi_desc->pir` for the highest pending vector.
- Dependencies/config: pulls in bitmap/find helpers plus `asm/posted_intr.h` for `struct pi_desc`.
- Integration role: thin public interface for VMX/TDX code that wants posted-interrupt services without depending on `posted_intr.c` internals.
- Risks: `pi_find_highest_vector()` hardcodes 256 interrupt vectors, matching x86 APIC semantics.
- Study notes: use this as the index of runtime hooks; the meaningful behavior lives in `posted_intr.c`.

## `sources/bpf-next/arch/x86/kvm/vmx/run_flags.h`
- Purpose: defines bit flags consumed by the VMX vmentry assembly path.
- Important symbols: `VMX_RUN_VMRESUME`, `VMX_RUN_SAVE_SPEC_CTRL`, `VMX_RUN_CLEAR_CPU_BUFFERS_FOR_MMIO`.
- Dependencies/config: relies on `BIT()` from kernel headers included indirectly by users.
- Integration role: ABI between C-side run preparation and `vmenter.S`.
- Risks: these bits are consumed in assembly by stack offsets and tests, so changes require tight synchronization with `vmenter.S`.
- Study notes: read alongside `__vmx_vcpu_run` in `vmenter.S`.

## `sources/bpf-next/arch/x86/kvm/vmx/sgx.c`
- Purpose: intercept/emulate VMX guest `ENCLS` behavior, mainly `ECREATE` and `EINIT`, while enforcing guest-visible SGX CPUID/BIOS policy and launch-control constraints.
- Important symbols: address translation helpers `sgx_get_encls_gva()`, `sgx_gva_to_gpa()`, `sgx_gpa_to_hva()`; `handle_encls_ecreate()` performs deep-copy/translate of `PAGEINFO` and SECS data; `handle_encls_einit()` validates and dispatches `sgx_virt_einit()`; `handle_encls()` is the main leaf dispatcher; `vmx_write_encls_bitmap()` programs VMCS `ENCLS_EXITING_BITMAP`.
- Dependencies/config: gated by module param `enable_sgx`; uses SGX host helpers (`sgx_virt_ecreate`, `sgx_virt_einit`), KVM MMU translation, VMX segment/flag helpers, CPUID leaf `0x12`, and nested VMX `vmcs12` policies.
- Integration role: enforces virtualization-specific SGX rules that hardware cannot fully virtualize, especially when guest CPUID allowed-1 settings differ from host or when launch-control MSRs must remain virtual.
- Risks: many error paths distinguish guest architectural faults from host/userspace failures; bad HVA/GPA handling exits to userspace rather than injecting guest faults; TOCTOU is explicitly defended for SECS contents by copying to kernel memory.
- Study notes: start with `handle_encls()`, then the bitmap logic in `vmx_write_encls_bitmap()`, then inspect `ECREATE` path because it exercises the most translation and policy checks.

## `sources/bpf-next/arch/x86/kvm/vmx/sgx.h`
- Purpose: SGX KVM interface plus `CONFIG_X86_SGX_KVM` stubs.
- Important symbols: `enable_sgx`, `handle_encls()`, SGX launch-key setup helpers, `vmx_write_encls_bitmap()`.
- Dependencies/config: compile-time split between full SGX virtualization support and stubbed no-op behavior; stub still traps all ENCLS if hardware supports ENCLS-VMEXIT.
- Integration role: keeps callers simple by providing a uniform SGX hook surface regardless of kernel config.
- Risks: the stub path still changes VMCS behavior via `ENCLS_EXITING_BITMAP`, so “disabled” does not mean “no effect”.
- Study notes: useful to understand which runtime paths are conditional on kernel config versus module parameter.

## `sources/bpf-next/arch/x86/kvm/vmx/tdx.c`
- Purpose: main Intel TDX backend for KVM/VMX. It handles TDX hardware setup, TD/vCPU lifecycle, SEAMCALL orchestration, protected guest entry/exit, MMU integration for Secure EPT, TDVMCALL emulation, posted interrupts, and TDX-specific ioctls.
- Important symbols: lifecycle/state helpers around `struct kvm_tdx` / `struct vcpu_tdx`; `tdx_hardware_setup()`, `tdx_vm_init()`, `tdx_td_init()`, `tdx_td_finalize()`, `tdx_vcpu_init()`; guest run path `tdx_vcpu_run()` / `tdx_handle_exit()` / `tdx_vcpu_enter_exit()`; MMU hooks `tdx_sept_set_private_spte()`, `tdx_sept_link_private_spt()`, `tdx_sept_remove_private_spte()`, `tdx_track()`; userspace-facing TDVMCALL conversions such as `tdx_map_gpa()`, `tdx_emulate_mmio()`, `tdx_get_quote()`.
- Dependencies/config: depends on TDX architectural headers and SEAMCALL wrappers from `asm/tdx.h`, VMX/VT abstractions, posted interrupts, KVM MMU/TDP MMU, misc cgroup accounting, CPU hotplug, and tracing. Gated by `enable_tdx` and several VMX platform capabilities.
- Integration role: this file is the TDX-specific implementation layer beneath generic KVM x86 and VMX code. It installs external S-EPT hooks into `vt_x86_ops`, exposes TDX ioctls, and translates TDX module exits into KVM exit reasons and emulation paths.
- Risks: heavy concurrency and lifecycle complexity. Correctness depends on mmu_lock ordering, vCPU association/disassociation across CPUs, careful handling of `TDX_OPERAND_BUSY`, and teardown rules around HKID release and control-page reclamation. Several code paths intentionally leak pages or disable TDX on unrecoverable module inconsistencies.
- Study notes: break it into domains: hardware setup, VM/vCPU init, run/exit path, MMU/S-EPT hooks, and ioctl/userspace bridge. The comments are unusually rich and define many invariants explicitly.

## `sources/bpf-next/arch/x86/kvm/vmx/tdx.h`
- Purpose: TDX VMX header exposing state structs, inline metadata/TDVPS accessors, and config-dependent stubs.
- Important symbols: `enum kvm_tdx_state`, `enum vcpu_tdx_state`, `struct kvm_tdx`, `struct vcpu_tdx`; `td_tdcs_exec_read64()`; macro-generated `td_vmcs_read/write*`, `td_management_*`, `td_state_non_arch_*` accessors from `TDX_BUILD_TDVPS_ACCESSORS`.
- Dependencies/config: depends on `tdx_arch.h`, `tdx_errno.h`, and `common.h` when `CONFIG_KVM_INTEL_TDX` is enabled; otherwise provides minimal dummy types/functions.
- Integration role: defines the private VM/vCPU extension objects stored behind generic `struct kvm` / `struct kvm_vcpu` and centralizes SEAMCALL field access idioms.
- Risks: accessors warn but mostly return zero on read failure, so callers must already treat failures as exceptional; macro-generated APIs are tightly coupled to TDX metadata encoding.
- Study notes: read this before `tdx.c`; it establishes the object model and the TDVPS/VMCS accessor pattern used everywhere.

## `sources/bpf-next/arch/x86/kvm/vmx/tdx_arch.h`
- Purpose: architectural constants and packed layout definitions for TDX field encodings, TD params, and SEPT metadata.
- Important symbols: field builders `BUILD_TDX_FIELD*`, class IDs, `TDCS_EXEC()`, `TDVPS_VMCS()`, `TDVPS_STATE_NON_ARCH()`, `struct td_params`, GPAW/config flags, TSC conversion macros, SEPT state helpers, and metadata field IDs such as `TD_MD_FIELD_ID_CPUID_VALUES`.
- Dependencies/config: pure architectural definition header; relies only on basic Linux types/macros.
- Integration role: shared encoding layer between KVM and the TDX module ABI. `tdx.c` uses it to build SEAMCALL operands and packed initialization structures.
- Risks: packed/aligned layout and bit encodings are ABI-sensitive; changes here would directly affect SEAMCALL correctness.
- Study notes: `struct td_params` and the GPAW/TSC macros are the most important pieces for understanding VM init and CPUID setup.

## `sources/bpf-next/arch/x86/kvm/vmx/tdx_errno.h`
- Purpose: symbolic SEAMCALL status/error codes and operand IDs.
- Important symbols: `TDX_SEAMCALL_STATUS_MASK`, fatal/non-recoverable codes, retry/busy codes like `TDX_OPERAND_BUSY`, metadata/readability errors, and operand IDs such as `TDX_OPERAND_ID_TDR`.
- Dependencies/config: standalone constants header.
- Integration role: lets `tdx.c` decode TDX module return values into KVM behavior, warnings, retry loops, or userspace-visible errors.
- Risks: callers often compare masked status and sometimes preserve low bits as operand detail; mixing full-code and masked-code comparisons incorrectly would be subtle.
- Study notes: useful to keep open while reading `TDX_BUG_ON`, retry loops, and ioctl setup paths.

## `sources/bpf-next/arch/x86/kvm/vmx/vmcs.h`
- Purpose: common VMCS utility/header for VMX code. Defines per-CPU current VMCS, cached host-state/control structures, and helpers for decoding interruption and VMCS field metadata.
- Important symbols: `struct vmcs_host_state`, `struct vmcs_controls_shadow`, `struct loaded_vmcs`; intr-info predicates like `is_nmi()`, `is_page_fault()`, `is_exception_with_error_code()`; VMCS field decoding helpers `vmcs_field_width()`, `vmcs_field_readonly()`, `vmcs_field_index()`.
- Dependencies/config: depends on VMX architectural encodings from `<asm/vmx.h>` and KVM capabilities.
- Integration role: shared substrate for both normal VMX execution and nested VMX emulation, especially for exit decoding and VMCS field introspection.
- Risks: these helpers are low-level and widely reused; incorrect field-width/index logic would corrupt generic VMREAD/VMWRITE emulation.
- Study notes: this is the common vocabulary used by `vmcs12.h`, nested VMX, and parts of TDX/VMX exit handling.

## `sources/bpf-next/arch/x86/kvm/vmx/vmcs12.c`
- Purpose: builds the table mapping supported VMCS encodings to offsets in `struct vmcs12`, filtered by host VMX capability.
- Important symbols: `kvm_supported_vmcs12_field_offsets[]`; macros `FIELD`, `FIELD64`; `cpu_has_vmcs12_field()` gates optional fields; `nested_vmx_setup_vmcs12_fields()` materializes the runtime offset table in `vmcs12_field_offsets[]` and `nr_vmcs12_fields`.
- Dependencies/config: depends on `vmcs12.h`, VMX capability helpers such as `cpu_has_vmx_ept()`, `cpu_has_vmx_encls_vmexit()`, etc.
- Integration role: core runtime support for nested VMX VMREAD/VMWRITE emulation and save/restore of the emulated L1 VMCS.
- Risks: the offset table must stay synchronized with `struct vmcs12`; optional fields must match actual hardware-exposed capabilities or L1 will see inconsistent virtual VMX behavior.
- Study notes: read together with `vmcs12.h`; this file answers “which fields exist at runtime”, while the header defines “where the fields live”.

## `sources/bpf-next/arch/x86/kvm/vmx/vmcs12.h`
- Purpose: defines KVM’s emulated nested-VMX control structure `struct vmcs12`, plus helpers to locate/read/write fields generically.
- Important symbols: `struct vmcs12`, `VMCS12_REVISION`, `VMCS12_SIZE`, `vmx_check_vmcs12_offsets()`, `get_vmcs12_field_offset()`, `vmcs12_read_any()`, `vmcs12_write_any()`.
- Dependencies/config: depends on `vmcs.h` for field-width decoding and uses compile-time offset assertions for migration ABI stability.
- Integration role: stable userspace/live-migration ABI for nested VMX state and the in-memory model that L1 manipulates via virtual VMREAD/VMWRITE.
- Risks: comments explicitly forbid changing existing field layout; this is migration-sensitive ABI. Generic read/write helpers trust the field-width metadata and computed offsets.
- Study notes: the offset checker is a key signal that layout compatibility is a hard constraint, not just an implementation detail.

## `sources/bpf-next/arch/x86/kvm/vmx/vmcs_shadow_fields.h`
- Purpose: declarative list of VMCS12 fields that are shadowed between L0 and L1, with RW/RO classification driven by macro inclusion.
- Important symbols: `SHADOW_FIELD_RW(...)` and `SHADOW_FIELD_RO(...)` invocations grouped by field width; comments explain why some VMX-instruction-result fields are intentionally not shadowed.
- Dependencies/config: intended for multiple inclusion under different macro definitions.
- Integration role: central source of truth for shadowed nested VMCS fields, likely consumed by code generators/macros elsewhere in VMX nested code.
- Risks: adding/removing fields has behavioral consequences beyond the list itself because sync logic assumes these sets; comments call this out explicitly.
- Study notes: the file is policy, not code flow. The comments are the main value: shadowing excludes fields touched by L0 VMX instruction emulation.

## `sources/bpf-next/arch/x86/kvm/vmx/vmenter.S`
- Purpose: assembly fastpath for entering/exiting VMX guest mode, plus IRQ/NMI-off event trampolines and a VMREAD error trampoline.
- Important symbols: `__vmx_vcpu_run`; `VMX_DO_EVENT_IRQOFF` macro; exit label `vmx_vmexit`; `vmx_do_nmi_irqoff`, `vmx_do_interrupt_irqoff`; `vmread_error_trampoline`.
- Dependencies/config: consumes `run_flags.h` bits, `kvm-asm-offsets.h` register offsets, x86 speculation-mitigation alternatives (`SPEC_CTRL`, `VERW`, `FILL_RETURN_BUFFER`, branch history clear), and host helper calls like `vmx_update_host_rsp` / `vmx_spec_ctrl_restore_host`.
- Integration role: lowest-level transition code between host and VMX guest. It loads guest GPRs, executes `VMLAUNCH`/`VMRESUME`, saves guest state on VM-exit, and performs post-exit mitigation/cleanup before returning to C.
- Risks: extremely ABI-sensitive. Stack layout, pushed arguments, and run-flag tests must match C callers exactly; speculation mitigations and “no returns before vmentry” comments are security-critical; VM-fail and fault fixups differ from normal VM-exit.
- Study notes: follow the stack frame carefully. The code saves `@vmx`, `@flags`, and `@regs`, calls `vmx_update_host_rsp`, maybe rewrites `SPEC_CTRL`, loads guest GPRs, does vmentry, then on `vmx_vmexit` stores guest GPRs back and restores host mitigations/state.
