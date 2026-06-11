# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc8180x.c

Source group: `group-003031-9eb9f9282a4f`
Grouped report: `Docs/researches/groups/group-003031-9eb9f9282a4f_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc8180x.c`
- Purpose: Qualcomm SC8180x TLMM pinctrl driver for main GPIO/pinmux fabric, with both DT and ACPI support.
- Important symbols/config:
  - `sc8180x_tiles[]` and `sc8180x_tile_info[]` model the SoC’s three TLMM tiles (`south`, `east`, `west`).
  - `PINGROUP_OFFSET`, `PINGROUP`, `SDC_QDSD_PINGROUP`, and `UFS_RESET` generate `msm_pingroup` entries with register layout/bitfield metadata.
  - `sc8180x_pins[]`, `sc8180x_functions[]`, and `sc8180x_groups[]` are the core static pin database; pins `190-193` are special non-GPIO-style UFS/SDC pins.
  - Two `msm_pinctrl_soc_data` variants exist: full DT data (`sc8180x_pinctrl`) and reduced ACPI data (`sc8180x_acpi_pinctrl`).
- Dependencies: relies on `pinctrl-msm.h` infrastructure, Linux platform/of/acpi resource handling, and `msm_pinctrl_probe()`.
- Integration role:
  - Exposes mux options for camera, QUP, QDSS, PCIe, audio, display, UIM, USB PHY, etc.
  - `sc8180x_pinctrl_add_tile_resources()` is the distinctive integration point: ACPI supplies one TLMM memory resource, and this code splits it into tile-named resources so the generic MSM pinctrl core can probe it like DT.
  - `sc8180x_pdc_map[]` wires GPIOs to wake IRQ/PDC lines for suspend/wakeup behavior.
- Risks:
  - Very large hand-maintained tables; mismatches between `*_groups[]`, `sc8180x_groups[]`, and pin numbering are easy to introduce.
  - ACPI and DT paths differ materially: ACPI omits function tables/wakeirq map and uses `reserved_gpios`; bugs may be path-specific.
  - Resource-tree surgery in `sc8180x_pinctrl_add_tile_resources()` (`insert_resource`, `remove_resource`, `platform_device_add_resources`) is sensitive to parent/resource assumptions.
  - Some group lists contain duplicates (`gpio12`, `gpio177`, `gpio186`, `gpio188`, repeated `nav_pps` entries), which may be intentional but are worth auditing.
- Study notes: focus on how tile-aware offsets work, especially pins `177-189` using `PINGROUP_OFFSET(..., 0x1e000, ...)`, and how `ngpios` differs between DT (`191`) and ACPI (`190`).
