# Research: sources/bpf-next/sound/pci/ice1712/amp.h

Source group: `group-004247-63c5f41f54ad`
Grouped report: `Docs/researches/groups/group-004247-63c5f41f54ad_research.md`

## `sources/bpf-next/sound/pci/ice1712/amp.h`
- Header for the AMP/AV-710 board backend: it declares subvendor IDs, a device-description string, WM8728 register constants, and `snd_vt1724_amp_cards[]`.
- `VT1724_SUBDEVICE_AUDIO2000` is deliberately defined as a dummy ID under the active branch, while `VT1724_SUBDEVICE_AV710` uses `0x12142417`; the comment notes both boards otherwise share the same real ID.
- `WM_DEV` and `WM_*` register constants are the protocol surface consumed by `amp.c`’s `wm_put()` initialization path.
- Study note: the dummy-ID workaround is the important design clue here; board selection cannot rely on PCI subvendor alone and must be resolved by higher-level VT1724 card matching logic.
