# Research: sources/bpf-next/net/802/Makefile

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/802/Makefile`
- Purpose: object composition for `net/802`.
- Important symbols/config: maps `CONFIG_LLC`/`CONFIG_ATALK` to `psnap.o`, `CONFIG_STP` to `stp.o`, `CONFIG_GARP` to `garp.o`, `CONFIG_MRP` to `mrp.o`.
- Dependencies: kernel kbuild.
- Integration role: shows which protocol helpers are reused across subsystems, especially `psnap.o` shared by LLC and AppleTalk.
- Risks: build-only file; no runtime logic.
- Study notes: `fc.o` and `fddi.o` are independent device helpers under `CONFIG_NET_FC` and `CONFIG_FDDI`.
