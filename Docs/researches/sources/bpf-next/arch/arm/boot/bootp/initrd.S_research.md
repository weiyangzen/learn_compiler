# Research: sources/bpf-next/arch/arm/boot/bootp/initrd.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/bootp/initrd.S`
- Purpose: wraps the external initrd file into the image as raw binary data.
- Important symbols/config: `initrd_start` and `initrd_end`, with `.incbin INITRD`.
- Dependencies/integration: `INITRD` is injected by `AFLAGS_initrd.o`; `init.S` uses these symbols to locate and move the payload.
- Risks/study notes: no validation here; correctness depends entirely on the build-time `INITRD` path and size/address handling elsewhere.
