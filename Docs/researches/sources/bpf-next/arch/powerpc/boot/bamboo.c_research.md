# Research: sources/bpf-next/arch/powerpc/boot/bamboo.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/boot/bamboo.c`
Board-specific boot-wrapper init for Bamboo. `bamboo_fixups()` applies 440EP clock fixups, SDRAM sizing, EMAC quiesce, and MAC address injection for `ethernet0/1`; `bamboo_init()` installs those fixups, sets reset hook to `ibm44x_dbcr_reset`, initializes the FDT, and starts the serial console.

Dependencies are shared 4xx/44x helpers and boot-wrapper platform ops. Integration role: board entrypoint used by the 44x wrapper image for Bamboo. Risk is primarily board hardcoding: fixed clock values and MMIO addresses must match the platform.
