# Research: sources/bpf-next/net/9p/Makefile

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/9p/Makefile`
- Purpose: object composition for 9P core and transports.
- Important symbols/config: `9pnet.o` from `mod.o client.o error.o protocol.o trans_common.o`; separate transport modules from single `trans_*.o`.
- Dependencies: kbuild.
- Integration role: shows protocol core is transport-agnostic and transports are modular add-ons.
- Risks: none at runtime.
- Study notes: each transport is a separate module target such as `9pnet_fd.o`, `9pnet_virtio.o`.
