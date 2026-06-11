# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/Makefile

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/Makefile`
- Purpose: object composition for the `brcmfmac` module.
- Important symbols/config: common include flags, base object list, protocol-conditional objects (`bcdc.o`, `msgbuf.o` families), bus-specific objects (`sdio.o`, `usb.o`, `pcie.o`), and optional `debug.o`, `tracepoint.o`, `of.o`, `dmi.o`, `acpi.o`.
- Dependencies/integration: also conditionally builds vendor plugin trees (`wcc`, `cyw`, `bca`) either as separate modules or linked-in core objects depending on whether `BRCMFMAC` is modular.
- Risks: the modular vs built-in split changes linkage for vendor plugins; symbol visibility and init ordering matter there.
- Study notes: this Makefile is the quickest view of `brcmfmac`’s architecture: core + protocol + bus + vendor overlay.
