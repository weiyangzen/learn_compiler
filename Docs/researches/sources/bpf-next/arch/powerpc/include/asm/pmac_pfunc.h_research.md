# Research: sources/bpf-next/arch/powerpc/include/asm/pmac_pfunc.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pmac_pfunc.h`
Purpose: framework API for Apple PowerMac “platform functions”, including parsed command blobs, driver handler registration, execution, and interrupt clients.

Important symbols/configuration: `pmf_handlers` is the core interpreter vtable with GPIO/register/I2C/config-space/delay/mask-compare hooks; `pmf_function` stores parsed function metadata, flags, and refcount; `pmf_irq_client` represents interrupt subscribers.

Dependencies: Linux lists, modules, kref, device tree nodes, and per-driver handler implementations.

Integration role: decouples platform-function bytecode parsing/execution from device-specific primitives; drivers register handlers once, and callers invoke functions by name/target/flags through `pmf_do_functions()` or `pmf_call_function()`.

Risks: typo in macro name `PMF_FLGAS_ON_TERM` looks accidental but is ABI-visible in source; callback rules are strict, especially IRQ client handlers being invoked under spinlock and forbidden from re-entering PMF APIs.

Study notes: `PMF_FLAGS_ON_DEMAND` is central to high-level calls; pointer arguments conventionally point to `u32`, which is easy to violate if a caller assumes native word-size pointers.
