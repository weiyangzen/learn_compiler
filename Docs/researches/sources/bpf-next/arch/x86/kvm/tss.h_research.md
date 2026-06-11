# Research: sources/bpf-next/arch/x86/kvm/tss.h

Source group: `group-000941-6649d61b8488`
Grouped report: `Docs/researches/groups/group-000941-6649d61b8488_research.md`

## `sources/bpf-next/arch/x86/kvm/tss.h`
Purpose: defines packed-by-convention software views of x86 Task State Segments for 32-bit and 16-bit task formats. This is low-level ABI-shaped data, not logic.

Important symbols/configuration:
- `struct tss_segment_32`: full 32-bit TSS image including privilege stack pointers, saved GPRs, segment selectors, `cr3`, `eip`, `eflags`, and I/O bitmap offset.
- `struct tss_segment_16`: reduced 16-bit TSS image with 16-bit register/selector fields.
- Include guard `__TSS_SEGMENT_H`.

Dependencies:
- Assumes kernel integer typedefs like `u32`/`u16` are already available via transitive includes; this header itself includes nothing.

Integration role:
- Provides layout definitions for KVM/x86 code that must interpret or synthesize guest TSS state exactly as the architecture specifies.

Risks:
- Layout fidelity is critical; field order/type mistakes would corrupt task-switch semantics or guest state decoding.
- No explicit packing attribute is shown, so correctness relies on natural layout matching the architecture.

Study notes:
- Compare the fields against Intel SDM task-state definitions if tracing task switch or I/O bitmap handling.
- `t` and `io_map` in the 32-bit TSS are especially relevant for trap/debug and I/O permission logic.
