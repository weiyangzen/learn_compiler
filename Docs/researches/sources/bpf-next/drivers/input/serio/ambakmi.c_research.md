# Research: sources/bpf-next/drivers/input/serio/ambakmi.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/serio/ambakmi.c`
- Purpose: serio driver for ARM AMBA PL050 KMI keyboard/mouse controllers.
- Important symbols: `struct amba_kmi_port`, interrupt handler `amba_kmi_int()`, polled write path `amba_kmi_write()`, clock/IRQ setup in `amba_kmi_open()`.
- Dependencies: AMBA bus, PL050 register definitions from `<linux/amba/kmi.h>`, clock framework, serio core.
- Integration role: platform serio host for ARM systems using PL050-compatible KMI blocks.
- Risks: manual resource management uses plain `kzalloc`/`kfree` and explicit `ioremap`/`iounmap`; probe error paths are easy to get wrong, though the visible ones are mostly handled. Writes return `SERIO_TIMEOUT` directly on TX busy exhaustion.
- Study notes: unlike many newer drivers here, it predates heavy `devm_*` use and is useful for understanding older serio host patterns.
