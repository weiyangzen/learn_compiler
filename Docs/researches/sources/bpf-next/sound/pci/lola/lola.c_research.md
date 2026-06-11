# Research: sources/bpf-next/sound/pci/lola/lola.c

Source group: `group-004251-1e03ed05a561`
Grouped report: `Docs/researches/groups/group-004251-1e03ed05a561_research.md`

## `sources/bpf-next/sound/pci/lola/lola.c`
- Purpose: top-level Lola controller/PCI driver. It manages BAR setup, CORB/RIRB command transport, interrupt servicing, codec tree discovery, and card creation before delegating PCM/clock/mixer details to sibling files.
- Key symbols/config: `corb_send_verb()`, `lola_update_rirb()`, and `rirb_get_response()` implement the pseudo-HDA verb path; `lola_interrupt()` handles stream and controller IRQs; `reset_controller()`, `setup_corb_rirb()`, and `lola_parse_tree()` perform hardware initialization; `lola_create()` and `__lola_probe()` assemble the ALSA card.
- Dependencies/integration: depends on `lola.h` register/verb definitions plus helpers from `lola_pcm.c`, `lola_clock.c`, `lola_mixer.c`, and optional `lola_proc.c`. Probe order is PCI enable -> BAR mapping -> controller reset -> IRQ request -> stream-count discovery from `DEVER` -> CORB/RIRB setup -> parse widgets -> create PCM/mixer/proc -> register card.
- Risks/study notes: the file is robust about transport failure, including fallback from IRQ-driven RIRB completion to polling mode. The main maintenance hazard is that controller init and codec tree parsing are tightly coupled to hardware-reported widget order and counts; any firmware/FPGA variation must still satisfy the expected vendor/function-type/capability sequence or probe aborts.
