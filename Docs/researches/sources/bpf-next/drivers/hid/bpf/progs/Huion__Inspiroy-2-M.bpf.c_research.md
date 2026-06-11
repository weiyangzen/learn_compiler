# Research: sources/bpf-next/drivers/hid/bpf/progs/Huion__Inspiroy-2-M.bpf.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__Inspiroy-2-M.bpf.c`
Another dual-mode Huion fixup, this time for the Inspiroy 2 M. It rewrites default pad and pen descriptors into tablet-friendly layouts, synthesizes a vendor-mode descriptor exposing pen plus tablet function keys, optionally disables duplicate default interfaces when a matching firmware ID udev property exists, and translates default/raw event streams into normalized pad wheel/button reports. Integration role mirrors the Dial 2 program but for a different device protocol and geometry. Risk/study point: this code also relies on exact descriptor lengths and magic report patterns, so it is brittle against firmware changes and only safe within the probed descriptor shapes.
