# Research: sources/bpf-next/drivers/usb/gadget/legacy/gmidi.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/gmidi.c`
- Purpose: legacy composite gadget exposing a USB MIDI function with configurable port counts and buffer sizing.
- Important symbols/config: module params `index`, `id`, `buflen`, `qlen`, `in_ports`, `out_ports`; `midi_bind()` populates `struct f_midi_opts` before adding one configuration.
- Dependencies/integration: acquires a `"midi"` function instance and uses standard composite string/config setup.
- Risks: parameter validation is not visible here, so invalid sizes/counts are left to the function implementation; global `f_midi`/`fi_midi` again assume a single instance.
- Study notes: another thin wrapper file; most interesting behavior is in how it maps ALSA-style module parameters into the generic MIDI gadget function.
