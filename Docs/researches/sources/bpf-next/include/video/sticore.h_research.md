# Research: sources/bpf-next/include/video/sticore.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/sticore.h`
Core STI firmware interface for HP graphics adapters: it defines ROM/region layouts, init/config/font/blit call argument blocks, cooked-font/ROM wrappers, the central `sti_struct`, and direct-call helpers like `sti_call`, `sti_putc`, and `sti_bmove`. Dependencies are low-level PA-RISC/IO facilities and PCI/device plumbing; major risks are firmware ABI fragility, 32/64-bit low-memory constraints, packed bitfields/physical-pointer conventions (`STI_PTR`), and interrupt-context latency noted in the file comments.
