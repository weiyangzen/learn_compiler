# Research: sources/bpf-next/drivers/mfd/qcom_rpm.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/qcom_rpm.c`
- Purpose: Qualcomm RPM core driver exposing the shared memory/IPC protocol used to request power-resource state changes and populate RPM-backed child devices.
- Important symbols/config: `struct qcom_rpm_resource` maps logical resource IDs to target/status/select IDs and payload sizes; `struct qcom_rpm_data` captures per-SoC firmware version plus request/ack register layout; several large static tables define resource maps for specific SoCs shown here.
- Dependencies: platform driver, MMIO, syscon/regmap for IPC doorbells, clk API for optional message RAM clock, DT child population, and public header `<linux/mfd/qcom_rpm.h>`.
- Integration role: probe validates firmware version from shared status registers, maps status/control/request windows out of one MMIO resource, resolves an IPC syscon phandle plus offset/bit, installs `ack`, `err`, and `wakeup` IRQs, and populates OF child devices.
- Risks: `qcom_rpm_write()` is synchronous and serializes all requests behind one mutex/completion, so a lost ACK or firmware mismatch stalls callers until timeout; `ack_status` only distinguishes timeout vs rejected bit, not richer failure causes; resource size mismatches are fatal via `WARN_ON`.
- Study notes: `qcom_rpm_write()` is the exported API of interest; it writes payload words to request RAM, sets one select bit, rings the IPC bit, and waits for `qcom_rpm_ack_interrupt()` to clear/selectively complete.
