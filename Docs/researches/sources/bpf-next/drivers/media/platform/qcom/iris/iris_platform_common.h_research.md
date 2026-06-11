# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_common.h

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_common.h`
Defines the platform-data contract shared by all SoC variants: constants, capability enums, clock/domain IDs, memory/UBWC/secure-region descriptors, and the large `struct iris_platform_data` used by probe, power, HFI, and buffer code. Important symbols are `platform_inst_fw_cap`/`platform_inst_fw_cap_type` for firmware-exposed controls, `platform_inst_caps` for per-instance limits, and `platform_clk_type`/`platform_clk_data` for abstracting named DT clocks. Integration risk is high because many subsystems assume these tables are internally consistent: missing sizes, mismatched `hfi_id`/`.set` handlers, or bad buffer/property arrays would break runtime setup without compile-time protection.
