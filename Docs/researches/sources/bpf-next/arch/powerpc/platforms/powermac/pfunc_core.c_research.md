# Research: sources/bpf-next/arch/powerpc/platforms/powermac/pfunc_core.c

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/pfunc_core.c`
- Purpose: generic parser/runtime for PowerMac platform functions stored in OF properties named `platform-do-*`, with dispatch to driver-specific handler tables and optional IRQ-client support.
- Important symbols/config: PMF opcode constants `PMF_CMD_*`, parser table `pmf_parsers[]`, object model `pmf_device` / `pmf_function`, registration API `pmf_register_driver()`, execution APIs `pmf_do_functions()`, `pmf_call_function()`, and IRQ client APIs.
- Dependencies: OF properties/phandles, module refcounting, krefs, per-device handler tables from files like `pfunc_base.c` and `low_i2c.c`.
- Integration role: this is the interpreter for Apple’s embedded platform microprograms. Other PowerMac subsystems register handler backends; this core parses property blobs once, stores function objects, then replays them on init/sleep/wake/on-demand/interrupt events.
- Risks: file header already admits missing race/refcount/locking cleanup. `pmf_find_device()` increments refs while callers may already hold `pmf_lock`, and function execution drops the spinlock around callbacks, so lifetime rules are subtle. Parser trusts 32-bit aligned property payloads and implements only supported opcodes.
- Study notes: start with `pmf_register_driver()` and `pmf_add_function_prop()` to see how OF properties become `pmf_function`s, then `pmf_parse_one()` to understand command execution. The handler ABI is defined by the parser call sites, not by separate schema in this file.
