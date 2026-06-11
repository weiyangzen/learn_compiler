# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_gen1.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_gen1.c`
Provides Gen1 SoC platform tables for `sm8250` and `sc7280`: decoder formats, encoder/decoder firmware capability tables, ICC/BW/clock/reset/power-domain tables, trusted-zone carveout config, and exported `iris_platform_data` instances. Key configuration includes Gen1 HFI property IDs, bitrate/QP/profile/level capability ranges, preset register write at `0xB0088`, and per-SoC limits like `num_vpp_pipe`, `fwname`, and `max_core_mbps`. It integrates directly with `iris_probe.c` through DT match data; study note is that `sc7280_data` mostly reuses `sm8250` tables and overrides only selected resources, so Gen1 maintenance is table-driven but prone to subtle copy/paste drift.
