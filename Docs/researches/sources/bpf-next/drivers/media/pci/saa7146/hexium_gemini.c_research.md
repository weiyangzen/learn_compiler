# Research: sources/bpf-next/drivers/media/pci/saa7146/hexium_gemini.c

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7146/hexium_gemini.c`
Board-specific V4L2 driver for Hexium Gemini cards on top of the SAA7146 video framework, with custom I2C programming of a KS0127B decoder and simple input/standard switching. Important pieces are the register tables `hexium_ks0127b`, `hexium_pal/ntsc/secam`, `hexium_input_select`, the `hexium` private struct, `hexium_attach()/detach()`, `std_callback()`, and PCI IDs bound through `saa7146_extension`; it depends on `saa7146_vv`, SMBus transactions, and the shared V4L2 input API. Risks/study notes: support is explicitly incomplete for Gemini Dual, initialization is almost entirely magic register writes, and input/standard setters mostly ignore error propagation beyond immediate I2C failure.
