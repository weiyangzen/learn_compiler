# Research: sources/bpf-next/drivers/nfc/Makefile

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/Makefile`
- Purpose: build map from NFC Kconfig symbols to object files/subdirectories.
- Important symbols/config: `obj-$(CONFIG_NFC_...)` lines route core and bus-specific drivers to either a subdirectory (`fdp/`, `pn544/`, `nfcmrvl/`) or a single object (`mei_phy.o`, `nfcsim.o`, `port100.o`, `virtual_ncidev.o`).
- Integration/risk/study notes: this file encodes the final module/object composition for the directory. It shows `CONFIG_NFC_MEI_PHY` builds a shared transport object used by MEI-based NFC drivers, and that `CONFIG_NFC_MRVL` is a multi-object composite from its own subtree.
