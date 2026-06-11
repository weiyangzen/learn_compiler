# Research: sources/bpf-next/drivers/pinctrl/spacemit/pinctrl-k1.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/spacemit/pinctrl-k1.c`
- Purpose: combined pinctrl/pinmux/pinconf driver for SpacemiT K1 and K3 SoCs, including register layout, DT parsing, electrical mapping, and large SoC pin tables.
- Important symbols: `struct spacemit_pinctrl`, `struct spacemit_pinctrl_data`, `spacemit_k1_pin_to_offset`, `spacemit_k3_pin_to_offset`, `spacemit_pctrl_dt_node_to_map`, `spacemit_pmx_set_mux`, `spacemit_pinconf_generate_config`, `spacemit_pinctrl_probe`, `k1_pinctrl_data`, `k3_pinctrl_data`.
- Dependencies: uses generic pinctrl helpers, `syscon_regmap_lookup_by_phandle` for APBC-protected IO-voltage switching, and metadata macros/types from `pinctrl-k1.h`.
- Integration role: supports both K1 and K3 by swapping per-SoC pin descriptors, pin-to-register mapping functions, power-domain-offset mapping, and drive-strength tables from OF match data.
- DT behavior: `pinmux` encodes pin in upper 16 bits and mux in lower 16; external-voltage pads require a valid `power-source` when group configuration needs drive-strength translation.
- Key electrical logic: `spacemit_pinconf_generate_config()` merges pull, strong pull, drive, Schmitt, slew, and optional power-source; for `IO_TYPE_EXTERNAL` it resolves 1.8 V vs 3.3 V and programs protected IO power-domain registers.
- Risks: pin lookup is linear over all pins, unlike Sophgo’s binary search; `spacemit_pinconf_get()` only supports `PIN_CONFIG_SLEW_RATE`; `if (!pin)` checks use pin number zero as failure in some paths, which is unsafe because pin 0 is valid.
- More risks: conflict detection between drive strength and slew rate is partial and prints with `pr_err()` rather than device-scoped logging; write path overwrites all non-mux configuration bits from generated value rather than masked updates.
- Study notes: K1 and K3 differ materially in pin-to-offset arithmetic and drive-strength encoding; the large static pin tables are the authoritative ABI between logical pin IDs and hardware banks.
