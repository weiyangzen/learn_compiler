# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-reg.h

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-reg.h`
Purpose: central register/bitfield map for the CX2388x family, covering PCI, DMA, video, audio, transport stream, VIP, GPIO/I2C, host interface, and RISC instruction encodings.

Important symbols/configuration: register offsets like `MO_PCI_INTSTAT`, `MO_VID_*`, `MO_TS_*`, `MO_I2C`; interrupt masks `PCI_INT_*`; audio mode flags `EN_*`; capture constants `CX23880_CAP_CTL_*`; color/pixel format constants; `RISC_*` opcodes; `GP_COUNT_CONTROL_*`.

Dependencies: included by `cx88.h`; consumers rely on these exact constants to program MMIO registers and generate DMA RISC programs.

Integration role: defines the ABI between software and cx88 hardware. All cx88 source files use these constants instead of raw addresses.

Risks: comments indicate potential uncertainty for some host-register addresses; large numbers of magic constants lack type safety; any wrong offset or bit definition would silently misprogram hardware.

Study notes: `MO_I2C_*`, `MO_SAMPLE_IO`, `AUD_*`, and `TS_*` are the most relevant clusters for the surrounding files here.
