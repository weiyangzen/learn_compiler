# Research: sources/bpf-next/drivers/mfd/sun6i-prcm.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/sun6i-prcm.c`
**Purpose:** builtin MFD splitter for Allwinner PRCM blocks, exposing clock/reset/analog subregions as child devices. **Key symbols:** `struct prcm_data`, resource slices for A31/A23, `sun6i_prcm_probe()`. **Dependencies/integration:** does not create a regmap; it simply passes the parent memory resource plus per-child offsets to `mfd_add_devices()`. **Risks/study notes:** because this is builtin and resource-driven, correctness depends heavily on the static offset tables and compatible-specific subdevice lists.
