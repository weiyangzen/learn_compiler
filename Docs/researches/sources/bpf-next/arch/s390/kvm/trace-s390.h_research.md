# Research: sources/bpf-next/arch/s390/kvm/trace-s390.h

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/kvm/trace-s390.h`
- Purpose: defines `TRACE_EVENT`s for higher-level s390 KVM VM/VCPU lifecycle, interrupt injection/delivery, CSS/AIS, reset, and gmap-notifier activity.
- Important symbols: events for VM/VCPU create/destroy/start-stop, interrupt injection (`kvm_s390_inject_vm`, `kvm_s390_inject_vcpu`, `kvm_s390_deliver_interrupt`), reset requests, stop requests, CSS enabling, AIS mode changes, adapter I/O suppression, and gmap notifications. `kvm_s390_int_type` and `get_irq_name()` map interrupt IDs to readable text.
- Dependencies: Linux tracepoint machinery plus constants/macros from KVM s390 interrupt definitions included indirectly by compilation context.
- Integration role: provides human-readable tracing for runtime analysis; it complements the debug-event macros in `kvm-s390.h` but is intended for ftrace/perf style tooling.
- Risks: symbolic mappings must stay aligned with interrupt enum values; otherwise traces become misleading rather than failing loudly.
- Study notes: this file is useful when correlating VM-level interrupt flow or CSS/AIS behavior; it is less instruction-focused than `trace.h`.
