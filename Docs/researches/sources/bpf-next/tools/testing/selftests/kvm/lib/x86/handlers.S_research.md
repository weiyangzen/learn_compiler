# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/x86/handlers.S

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/handlers.S`
- Purpose: assembly exception-entry shim for x86 guests that saves GPRs, calls `route_exception`, restores state, discards vector/error code, and returns with `iretq`.
- Important symbols/config: `handle_exception`, generated wrapper table `idt_handlers`, `HANDLERS` macro emitting 256 stubs, explicit handling of vectors with and without hardware error codes.
- Dependencies/integration/risk/study notes: tightly coupled with `processor.c`’s IDT setup and `struct ex_regs` stack layout expected by `route_exception()`. Risk is ABI brittleness: any mismatch in pushed register order, error-code handling, or handler table layout breaks exception dispatch silently and catastrophically. Study alongside `vm_init_descriptor_tables()` and `route_exception()`.
