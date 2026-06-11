# Research: sources/bpf-next/drivers/usb/gadget/function/u_midi.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_midi.h`
- Purpose: option container for classic USB MIDI gadget instances.
- Key symbols: `struct f_midi_opts` stores instance metadata (`index`, `id`, `interface_string`), port counts, buffer length, queue length, mutex, and refcount.
- Dependencies: USB composite framework.
- Integration role: configfs or programmatic gadget assembly can parameterize MIDI interface naming and buffering without embedding policy into transport code.
- Risks: string ownership/lifetime is not described here; users must manage `id` and `interface_string` consistently.
- Study notes: `buflen` and `qlen` are the main throughput/latency knobs visible in this subset.
