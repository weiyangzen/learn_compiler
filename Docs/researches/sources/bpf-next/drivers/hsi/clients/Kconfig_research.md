# Research: sources/bpf-next/drivers/hsi/clients/Kconfig

Source group: `group-001873-b8db902c8944`
Grouped report: `Docs/researches/groups/group-001873-b8db902c8944_research.md`

## `sources/bpf-next/drivers/hsi/clients/Kconfig`
Purpose: Kconfig for HSI client drivers.

Important symbols/configuration: `NOKIA_MODEM`, `CMT_SPEECH`, `SSI_PROTOCOL`, `HSI_CHAR`; dependency chains are explicit, especially `NOKIA_MODEM` requiring both `SSI_PROTOCOL` and `CMT_SPEECH`, and `SSI_PROTOCOL` depending on `PHONET` and `OMAP_SSI`.

Dependencies: `CONFIG_HSI` plus protocol/platform symbols.

Integration role: exposes the client drivers implemented under `drivers/hsi/clients/`, and encodes that the Nokia modem “meta-client” depends on the lower-level speech and SSI protocol pieces.

Risks: configuration coupling is significant. `NOKIA_MODEM` cannot stand alone, and `SSI_PROTOCOL` is platform-specific, so build availability is narrow by design.

Study notes: this is the quickest way to see the intended stack layering: modem wrapper on top of SSI protocol and CMT speech, plus an independent generic char device.
