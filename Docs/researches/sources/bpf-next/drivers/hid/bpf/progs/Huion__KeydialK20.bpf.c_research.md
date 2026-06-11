# Research: sources/bpf-next/drivers/hid/bpf/progs/Huion__KeydialK20.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__KeydialK20.bpf.c`
- Purpose: unified USB Keydial K20 fixup for both firmware mode and tablet/raw mode, with descriptor replacement plus event translation into a stable tablet-pad report.
- Important symbols/config: firmware ID prefix `HUION_T21h_`, descriptor sizes `18/135/108`, report IDs for keyboard/puck/vendor traffic, and persistent `last_button_state`.
- Dependencies: descriptor construction uses `hid_report_helpers.h`; mode selection depends on `UDEV_PROP_HUION_FIRMWARE_ID`; the pad descriptor and vendor descriptor intentionally share the same synthetic event layout.
- Integration role: `k20_fix_rdesc` disables pad/puck nodes when udev marks raw mode, otherwise patches firmware-mode pad descriptor and always rewrites the vendor descriptor; `k20_fix_events` handles raw vendor reports directly or firmware-mode keyboard shortcut reports via a hardcoded key/modifier mapping into a 19-button bitfield.
- Risks: firmware-mode wheel/puck events are explicitly considered unreliable and mostly ignored, so full fidelity requires raw mode; descriptor matching is size-based; button mapping logic assumes the observed shortcut profile.
- Study notes: raw mode preserves wheel data from `data[5]`, including converting `2` to `0xff` for negative motion; firmware mode intentionally emits wheel `0` even when the physical dial exists, documenting a functional limitation of this compatibility path.
