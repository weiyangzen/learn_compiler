# Research: sources/bpf-next/drivers/hid/bpf/progs/WALTOP__Batteryless-Tablet.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/WALTOP__Batteryless-Tablet.bpf.c`
- Purpose: full descriptor replacement plus pen event normalization for a Waltop tablet, adding a secondary barrel switch, correcting tilt ranges, and remapping pressure to a more usable curve.
- Important symbols/config: `EXPECTED_RDESC_SIZE 335`, `PEN_REPORT_ID 16`, button bit masks (`TIP_SWITCH`, `BARREL_SWITCH`, `SECONDARY_BARREL_SWITCH`), `last_button_state`, and the helper functions `bitwidth32`, `floor_log2_32`, `scaled_log2`.
- Dependencies: replaces the entire descriptor with `fixed_rdesc`; event logic depends on the new descriptor layout and on BPF builtins like `__builtin_clzg`.
- Integration role: `hid_fix_rdesc` unconditionally copies the fixed descriptor and returns its size; `waltop_fix_events` rewrites ambiguous pen-button combinations into `Secondary Barrel Switch` when possible and rescales pressure, linearly for low values and logarithmically above ~102.
- Risks: full-descriptor replacement is brittle if firmware packet formats differ from the documented one; the secondary-button reinterpretation is based on behavioral inference, not confirmed device semantics; pressure remapping is heuristic and changes input feel.
- Study notes: this is the most algorithmic file in the set, with actual signal processing for pressure rather than only descriptor surgery; comments explicitly acknowledge uncertainty around whether the physical button might really be an eraser/invert path.
