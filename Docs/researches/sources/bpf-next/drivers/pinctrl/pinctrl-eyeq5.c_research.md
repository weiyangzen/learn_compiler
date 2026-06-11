# Research: sources/bpf-next/drivers/pinctrl/pinctrl-eyeq5.c

Source group: `group-003018-4fe8aea6aa0e`
Grouped report: `Docs/researches/groups/group-003018-4fe8aea6aa0e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-eyeq5.c`
- Purpose: Mobileye EyeQ5/EyeQ6L+ pinctrl driver that exposes pin groups, muxing, and generic pinconf on top of an OLB syscon MMIO block. The design is intentionally simple: each group is exactly one pin, and each pin has only two mux states, `gpio` or one pin-specific alternate function.
- Important symbols/config:
  - `enum eq5p_regs` defines per-bank register roles: pull-down, pull-up, low/high drive-strength words, and mux select (`IOCR`).
  - `struct eq5p_bank` maps bank-local register offsets; `struct eq5p_match_data` packages SoC-specific pins/functions/banks; `struct eq5p_pinctrl` is runtime state.
  - `eq5p_eyeq5_*` and `eq5p_eyeq6lplus_*` tables are the core SoC data: pin descriptors, function-to-group lists, bank layouts, and `of` match payloads.
  - `EQ5P_GPIO_FUNC_SELECTOR` is a hard ABI assumption: function index 0 must be GPIO.
  - `eq5p_pinconf_get/set()` implement generic bias and drive-strength handling; drive strength is a raw 2-bit field, not translated to mA.
- Dependencies/integration:
  - Uses Linux pinctrl core ops (`pinctrl_ops`, `pinmux_ops`, `pinconf_ops`) plus `pinconf_generic_dt_node_to_map_pin` and `pinctrl_utils_free_map` for DT parsing.
  - Probed as an `auxiliary_driver`; `eq5p_probe()` gets SoC match data from the parent OF node and the MMIO base from `dev_get_platdata()`.
  - `eq5p_pin_to_bank_offset()` abstracts bank-local addressing across EyeQ5’s two banks and EyeQ6L+’s single bank.
- Risks:
  - `eq5p_pinconf_set()` calls `eq5p_pinconf_set_drive_strength()` but ignores its return value; invalid drive strength can log `-EINVAL` without aborting the overall config call.
  - Register updates are plain read/modify/write via `eq5p_update_bits()` with no explicit locking in this file.
  - Debug path (`eq5p_pinctrl_pin_dbg_show()`) linearly scans all alternate functions/groups to recover the active function name; correctness depends on the “exactly two functions per pin” model staying true.
- Study notes:
  - The mux model is bit-per-pin in `IOCR`: `0` means GPIO, `1` means “that pin’s alternate function”.
  - Bias state is represented by independent PU/PD bits, so debug can report `"both"` even though setter paths try to keep them mutually exclusive.
  - EyeQ5 and EyeQ6L+ largely share runtime logic; almost all SoC variation is pushed into static descriptor tables.
