# Research: sources/bpf-next/drivers/interconnect/qcom/smd-rpm.c

Source group: `group-002044-c146c3ef8b6a`
Grouped report: `Docs/researches/groups/group-002044-c146c3ef8b6a_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/smd-rpm.c`
Purpose: small runtime wrapper that exposes Qualcomm RPM-over-SMD transport services to interconnect code, distinct from the large SoC topology tables above.

Important symbols/configuration:
- Global `icc_smd_rpm` caches the RPM SMD handle obtained from the parent device.
- `struct icc_rpm_smd_req` is the wire-format payload for bandwidth requests: key, size, value, all little-endian.
- `RPM_KEY_BW` is the bandwidth request key used by `qcom_icc_rpm_smd_send()`.
- Exported helpers:
  - `qcom_icc_rpm_smd_available()` reports whether transport is bound.
  - `qcom_icc_rpm_smd_send()` sends a generic bandwidth vote.
  - `qcom_icc_rpm_set_bus_rate()` sends RPM clock-rate votes using `struct rpm_clk_resource`; branch clocks are coerced to boolean on/off.

Dependencies/integration:
- Depends on `linux/soc/qcom/smd-rpm.h` and local `icc-rpm.h`.
- Intended as a proxy/transport shim: topology drivers or shared ICC RPM code can call the exported helpers once the `icc_smd_rpm` platform device has probed.
- Probe expects `dev_get_drvdata(pdev->dev.parent)` to return a valid `qcom_smd_rpm` handle.

Risks:
- Single global transport pointer means ordering matters; callers must honor `qcom_icc_rpm_smd_available()` or handle absence.
- There is no locking or refcounting visible here; correctness depends on driver lifetime/order guarantees from the platform framework.
- `qcom_icc_rpm_set_bus_rate()` assumes `rpm_clk_resource` fields are valid and transport-ready; this file does not validate them.

Study notes:
- This is the only file here with real imperative logic rather than topology declarations.
- Endianness handling is explicit via `cpu_to_le32()`, which is relevant if studying RPM ABI layout or transport compatibility.
