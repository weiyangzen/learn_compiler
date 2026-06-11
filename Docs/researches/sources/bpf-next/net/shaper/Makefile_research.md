# Research: sources/bpf-next/net/shaper/Makefile

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/shaper/Makefile`
Purpose: build manifest for the net shaper subsystem.

Important symbols/configuration: `obj-y += shaper.o shaper_nl_gen.o` means the subsystem is always built into this tree subset, with one handwritten implementation file and one generated netlink bindings file.

Dependencies: the generated `shaper_nl_gen.c` must be present and consistent with the YAML netlink spec mentioned in comments there.

Integration role: minimal wiring so the generic netlink family and core shaper logic become part of `net/`.

Risks: no conditional build guard here, so availability is assumed by the surrounding kernel configuration. Regeneration drift between the spec and generated file is a maintenance concern, not visible in this Makefile itself.

Study notes: useful mainly to confirm there are only two compilation units in this subsystem subset.
