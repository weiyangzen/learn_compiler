# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/soc.c

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/soc.c`
Purpose: platform-device frontend for the MT7628 integrated WMAC, mirroring PCI bring-up but sourcing IRQ and MMIO resources from device tree/platform resources.

Important symbols/configuration:
- `of_wmac_match` only matches `"mediatek,mt7628-wmac"`.
- `mt76_wmac_probe()` gets platform IRQ/resource, allocates `mt7603_dev`, initializes MMIO, reads revision, disables interrupts, requests shared IRQ, and registers the device.
- `MODULE_FIRMWARE` entries reference MT7628 firmware names, not MT7603 PCI firmware.

Dependencies:
- Linux platform bus and OF matching.
- Same common mt7603 ops and registration routines as the PCI path.

Integration role:
- SoC transport shim for the integrated wireless block.
- Exports `mt76_wmac_driver` for registration by module glue.

Risks:
- Same common-resource lifetime assumptions as `pci.c`.
- Probe path is nearly duplicated from PCI; future changes can drift between frontends.

Study notes:
- The key distinction from `pci.c` is transport discovery only; most runtime behavior is shared.
- Firmware naming here is the clearest visible indicator of MT7628-specific support.
