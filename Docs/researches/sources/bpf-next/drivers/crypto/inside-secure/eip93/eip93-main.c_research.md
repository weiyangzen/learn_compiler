# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-main.c

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-main.c`
Purpose: top-level EIP93 platform driver: probes hardware, initializes rings/registers, registers crypto algorithms, handles IRQ/tasklet completions, and tears everything down.  
Important symbols/configuration: `eip93_algs[]` is the registration manifest; `eip93_register_algs()/unregister_algs()` gate algorithms by hardware option bits; `eip93_handle_result_descriptor()` routes completions by descriptor flags; `eip93_initialize()` programs clocks, thresholds, and ring mode.  
Dependencies: platform/OF/IRQ infrastructure, ring/DMA helpers from `eip93-common.c`, algorithm templates from cipher/hash/AEAD files, and the register map in `eip93-regs.h`.  
Integration role: binds everything together into the Linux crypto framework and provides the interrupt-driven completion path for all EIP93 operations.  
Risks/study notes: `devm_request_threaded_irq()` return value is assigned but not checked before continuing probe; global static algorithm templates are mutated with per-device pointers, so multiple EIP93 instances would share writable registration state; completion dispatch relies on `desc_flags` tagging from submission helpers.
