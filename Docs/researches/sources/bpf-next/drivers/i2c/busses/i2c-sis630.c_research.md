# Research: sources/bpf-next/drivers/i2c/busses/i2c-sis630.c

Source group: `group-001914-c8ead56650f4`
Grouped report: `Docs/researches/groups/group-001914-c8ead56650f4_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-sis630.c`
- Purpose/integration: SMBus host driver for SiS630/730/760/964 families, using PCI to discover an ACPI I/O window and then exposing one global adapter with optional fast clock selection.
- Important symbols/config: `sis630_setup()` enables ACPI via PCI config and chooses the SMBus register offset (`+0x80` or `+0xE0` on 760/964); normal transactions go through `sis630_transaction_*()`, while `sis630_block_data()` implements chunked block I/O in 8-byte segments using `BYTE_DONE_STS`; module params `high_clock` and `force` change host clocking and unsupported-device admission.
- Risks/study notes: `force` is explicitly dangerous, all controller state is global/singleton, and hardware differences are papered over with a few offset/bit assumptions; block mode is the most complex path and worth studying separately from word/byte transactions; timeout and collision recovery are shallow and rely on register poking rather than full controller reset.
