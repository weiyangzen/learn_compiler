# Research: sources/bpf-next/rust/kernel/irq/request.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/irq/request.rs`
- Purpose: safe Rust wrappers for `request_irq`/`request_threaded_irq`, centered on `IrqRequest`, `Registration<T: Handler>`, and `ThreadedRegistration<T: ThreadedHandler>`, with `IrqReturn`/`ThreadedIrqReturn` mirroring C `irqreturn_t` values.
- Important symbols: `Handler` and `ThreadedHandler` traits define hard-IRQ and threaded callbacks; `RegistrationInner` stores `irq` plus the `cookie` passed to C and frees it in `PinnedDrop`; `try_synchronize`/`synchronize` expose `synchronize_irq`.
- Dependencies/integration: depends on `Device<Bound>`, `Devres`, `Flags`, `Arc`, `Box`, pin-init, and `bindings::{request_irq, request_threaded_irq, free_irq}`; the `cookie` is a stable pointer to the pinned Rust registration object, so this module is the Rust IRQ registration bridge for device drivers.
- Risks/study notes: correctness relies on pinning and the invariant that callback cookies always point at still-live registrations; callbacks assume device unbind cannot race because IRQ removal happens first; `unsafe fn IrqRequest::new` pushes IRQ validity checking to callers; there is a visible typo in the invariant comment (`ìrq`).
