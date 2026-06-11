# Research: sources/bpf-next/drivers/i2c/busses/i2c-tegra-bpmp.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-tegra-bpmp.c`
- Purpose: NVIDIA Tegra I2C adapter that proxies transfers to BPMP firmware using the BPMP MRQ I2C ABI instead of direct MMIO.
- Important symbols/config: `struct tegra_bpmp_i2c` stores adapter, BPMP handle, and firmware bus ID; `tegra_bpmp_serialize_i2c_msg()` converts Linux `i2c_msg` arrays into BPMP’s serialized request format with translated flags; `tegra_bpmp_i2c_deserialize()` scatters returned read data back into read messages; `tegra_bpmp_i2c_msg_xfer()` performs `tegra_bpmp_transfer()` or atomic transfer and maps BPMP error codes to Linux errno. DT requires `nvidia,bpmp-bus-id`.
- Dependencies/integration: Depends on Tegra BPMP core/ABI headers and exposes both normal and atomic transfer entry points via `i2c_algorithm`.
- Risks/study notes: Buffer sizing is bounded by firmware ABI maxima (`TEGRA_I2C_IPC_MAX_*`), so oversize message sequences fail early. This file does not touch hardware timing or PM directly; correctness depends on strict agreement with firmware’s serialized wire format and error contract.
