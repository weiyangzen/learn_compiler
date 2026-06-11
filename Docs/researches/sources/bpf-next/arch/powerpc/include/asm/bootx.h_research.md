# Research: sources/bpf-next/arch/powerpc/include/asm/bootx.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/bootx.h`
Purpose: describes BootX bootloader data structures passed from classic MacOS boot flow. It preserves an older device-tree serialization format no longer matching current `prom.h`.
Key symbols/config: `BOOTX_COLORTABLE_SIZE`, `struct bootx_dt_prop`, `struct bootx_dt_node`, `bootx_init()`. Depends on `uapi/asm/bootx.h`.
Integration/risk/study: ABI layout matters: fields are fixed-width integer offsets/handles, not native pointers. Useful when studying early boot compatibility for old Power Macintosh paths.
