# Research: sources/bpf-next/net/ethtool/cmis_fw_update.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/cmis_fw_update.c`
Purpose: orchestrates CMIS module firmware flashing using the CDB transport: feature discovery, download start, block writes via LPL or EPL, completion, run, commit, and final PHY reset. Important symbols: `ethtool_cmis_fw_update()`, `cmis_fw_update_fw_mng_features_get()`, `cmis_fw_update_start_download()`, `cmis_fw_update_write_image_lpl()/..._epl()`, `cmis_fw_update_complete_download()`, `cmis_fw_update_run_image()`, and `cmis_fw_update_commit_image()`. Dependencies/integration: sits above `cmis_cdb.c`, consumes firmware blobs from `struct firmware`, emits progress/error notifications via `module_fw.h`, and uses `dev->ethtool_ops->reset()` for the final reset. Risks/study notes: the path reinitializes CDB state after `RUN_FW_IMAGE` because firmware reset can change capabilities; failures after download can leave the module mid-update; `start_cmd_payload_size` from the module is copied into a fixed `vendor_data` array with no visible bounds clamp here, which is a key code-review point.
