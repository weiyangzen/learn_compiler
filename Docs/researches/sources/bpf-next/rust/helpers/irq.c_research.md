# Research: sources/bpf-next/rust/helpers/irq.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/irq.c`
Purpose: Exposes `request_irq()` to Rust.

Important symbols/configuration: `rust_helper_request_irq`.

Dependencies/integration: Enables Rust drivers to register C ABI IRQ handlers.

Risks: Handler ABI, `dev_id` lifetime, and shared-IRQ flags are all unmanaged here.

Study notes: Expect higher-level Rust abstractions elsewhere to provide safer IRQ registration.
