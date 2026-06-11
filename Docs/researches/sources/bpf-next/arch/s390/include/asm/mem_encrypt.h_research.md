# Research: sources/bpf-next/arch/s390/include/asm/mem_encrypt.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/mem_encrypt.h`
Declaration-only interface for changing page encryption state: `set_memory_encrypted()` and `set_memory_decrypted()`. Integration likely ties into protected virtualization or UV memory ownership, but no policy or metadata is visible here.
