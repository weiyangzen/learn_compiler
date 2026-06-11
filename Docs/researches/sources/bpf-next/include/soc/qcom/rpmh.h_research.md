# Research: sources/bpf-next/include/soc/qcom/rpmh.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/qcom/rpmh.h`
- Purpose: public API for Qualcomm RPMh writes and cache invalidation.
- Important symbols: `rpmh_write`, `rpmh_write_async`, `rpmh_write_batch`, and `rpmh_invalidate`.
- Dependencies: `<soc/qcom/tcs.h>` and `<linux/platform_device.h>`; config-gated by `CONFIG_QCOM_RPMH`.
- Integration role: hides the transport details of sending TCS requests to the RPMh controller; clients submit `tcs_cmd` arrays and choose sync/async/batch behavior.
- Risks: disabled-config stubs always return `-ENODEV`, so consumers must propagate or handle that. Async semantics are split across this API and `tcs_cmd.wait`, which can be subtle.
- Study notes: read alongside `tcs.h`; that file defines the request payload model this header consumes.
