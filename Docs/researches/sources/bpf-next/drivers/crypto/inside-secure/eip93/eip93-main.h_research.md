# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-main.h

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-main.h`
Purpose: core EIP93 constants, flag macros, ring/device structs, and algorithm-template definition.  
Important symbols/configuration: algorithm/mode/operation bitmasks, descriptor flag bits, `IS_*` helpers, `struct eip93_device`, `struct eip93_ring`, `enum eip93_alg_type`, and `struct eip93_alg_template`.  
Dependencies: Linux crypto internal headers, bitfield helpers, IRQ types.  
Integration role: this is the common contract shared by every EIP93 source file.  
Risks/study notes: flags are heavily overloaded across cipher/hash/AEAD code; `struct eip93_alg_template` embeds a live `eip93` pointer inside global algorithm objects, which is convenient but hostile to multi-instance isolation.
