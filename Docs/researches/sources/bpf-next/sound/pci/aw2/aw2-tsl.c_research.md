# Research: sources/bpf-next/sound/pci/aw2/aw2-tsl.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/aw2/aw2-tsl.c`
Purpose: Constant timeslot-list programming for the SAA7146 audio serial interface used by Audiowerk2.

Important symbols/configuration: bitfield macros `TSL_*` and two eight-entry tables `tsl1[]` and `tsl2[]` describing word-select/data-slot mapping for analog/digital input/output lanes.

Dependencies: textually included by `aw2-saa7146.c`.

Integration role: `snd_aw2_saa7146_setup()` writes these tables into `TSL1`/`TSL2` hardware registers to establish the card’s serial audio routing.

Risks: inclusion-as-source again prevents independent compilation/testing. The mapping is hardware-specific and sparsely abstracted.

Study notes: comments are valuable here; they explain the exact WS/SD pin usage and timing layout much better than the code alone.
