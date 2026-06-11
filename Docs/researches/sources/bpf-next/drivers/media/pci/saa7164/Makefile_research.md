# Research: sources/bpf-next/drivers/media/pci/saa7164/Makefile

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/Makefile`
Assembles the `saa7164` module from core, bus/cmd/api, buffer, firmware, DVB, encoder, and VBI objects, and adds tuner/front-end include paths. Integration-wise this shows the architectural split: transport/control (`-bus`, `-cmd`, `-api`), board data (`-cards`), and per-function blocks (`-dvb`, `-encoder`, `-vbi`, `-buffer`). Study note: dependency on tuner/front-end headers matches the board table’s virtual-I2C design.
