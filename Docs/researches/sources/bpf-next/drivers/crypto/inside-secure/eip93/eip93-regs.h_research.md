# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-regs.h

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-regs.h`
Purpose: hardware register and bitfield map for EIP93, plus packed hardware-facing descriptor/state/SA-record structs.  
Important symbols/configuration: PE control/status bits, ring registers, interrupt registers, SA command fields, option/revision bits, and packed `struct sa_record`, `struct sa_state`, `struct eip93_descriptor`.  
Dependencies: standard bitfield macros and consumers in all EIP93 `.c` files.  
Integration role: defines the ABI between driver memory and the engine’s DMA/register interface.  
Risks/study notes: the `user_id` split into high 16-bit descriptor flags and low 16-bit IDR slot is central to async completion on 64-bit systems; packed structs and bit encodings are ABI-sensitive; there are spelling inconsistencies like `CHIPER`/`LENGHT`, but they are internal macro names.
