# Research: sources/bpf-next/drivers/power/supply/qcom_battmgr.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/qcom_battmgr.c`
- Purpose: Qualcomm PMIC GLINK battery manager client that exposes battery, USB, wireless, and sometimes AC power-supply devices by proxying requests to remote firmware.
- Important symbols: `struct qcom_battmgr`, request/response structs built around `struct pmic_glink_hdr`, variant-specific descriptors (`sc8280xp_*`, `sm8350_*`, `sm8550_*`, `x1e80100_*`), and callbacks split between SC8280XP-style status/info messages and SM8350-style property RPCs.
- Configuration and dependencies: depends on the auxiliary bus, `pmic_glink`, PDR service state notifications, optional parent OF match data to choose the variant, and parent `nvmem` cells `charge_limit_en`, `charge_limit_end`, `charge_limit_delta` for charge-threshold defaults.
- Integration role: probe registers the appropriate power-supply set for the SoC family, allocates a GLINK client, and requests firmware notifications when the remote battmgr service comes up; supplier relationships mark USB/WLS/AC as supplying `"battery"`.
- Behavior: all RPCs serialize on `battmgr->lock` because concurrent firmware requests can wedge the service; SC8280XP/X1E derive AC/USB/WLS online state from the battery status message, while SM8350/SM8550 fetch each property class explicitly.
- Risks and study notes: `qcom_battmgr_set_charge_start_threshold()` and `_end_threshold()` unconditionally return `0` even if the underlying GLINK request fails, which can hide configuration errors; service availability gates most getters with `-EAGAIN`, and a 1-second completion timeout means firmware stalls surface directly to userspace.
