# Research: sources/bpf-next/drivers/net/ethernet/rocker/Makefile

Source group: `group-002633-ae21202c2363`
Grouped report: `Docs/researches/groups/group-002633-ae21202c2363_research.md`

## `sources/bpf-next/drivers/net/ethernet/rocker/Makefile`
- Purpose: build recipe for the Rocker driver objects.
- Important symbols/configuration: `obj-$(CONFIG_ROCKER) += rocker.o`; composite object `rocker-y := rocker_main.o rocker_tlv.o rocker_ofdpa.o`.
- Dependencies: build depends on three translation units, implying clear separation between main PCI/device logic, TLV encoding/decoding, and OF-DPA world implementation.
- Integration role: selecting `CONFIG_ROCKER` links all three pieces into one module.
- Risks: none in isolation, but it signals that `rocker.h`/`rocker_hw.h` are shared interfaces across multiple C files.
- Study notes: use this to prioritize reading order: main logic, then TLV helpers, then OF-DPA behavior.
