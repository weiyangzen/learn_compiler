# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/core.c

Source group: `group-002721-8c67a5e6d94e`
Grouped report: `Docs/researches/groups/group-002721-8c67a5e6d94e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/core.c`
- Purpose: main ath10k core bring-up/orchestration file. It selects hardware parameters, loads board/firmware/calibration artifacts, boots firmware through BMI/HTC/WMI/HTT/HIF, manages stop/restart/recovery, and wires optional facilities like coredump, debug, LEDs, and BT coexistence.
- Important symbols/config:
  - Module params: `ath10k_debug_mask`, `ath10k_cryptmode_param`, `uart_print`, `skip_otp`, `fw_diag_log`, `ath10k_frame_mode`, `ath10k_coredump_mask`.
  - `ath10k_hw_params_list[]`: per-chip/per-bus capability table; this is the central hardware compatibility matrix and includes firmware directories, board sizes, clocks, credit quirks, diagnostic download support, peer counts, SAR/coex/restart behavior.
  - Firmware feature string table `ath10k_core_fw_feature_str[]` and helpers expose feature bitmaps from firmware metadata.
- Dependencies/integration:
  - Heavy dependency on BMI (`ath10k_bmi_*`) for pre-boot memory/register programming and OTP execution.
  - Uses HIF/HTC/WMI/HTT layers in strict boot order via `ath10k_core_start()`.
  - Board/firmware selection depends on DMI, DT, NVMEM, calibration files, and device IDs; `ath10k_core_probe_fw()` is the probe-time capability discovery path before mac80211 registration.
  - Recovery path integrates with coredump (`ath10k_coredump_submit()`), mac80211 restart, and driver workqueues.
- Key flows:
  - Firmware/board parsing: `ath10k_core_fetch_firmware_api_n()` parses IE-based `firmware-*.bin`; board fetch supports API 2 IE search with multiple fallback board names, then API 1 flat files.
  - Calibration precedence: pre-cal NVMEM/file/DT, then normal cal NVMEM/file/DT/EEPROM, then OTP fallback.
  - Boot path: configure target -> calibration/OTP -> firmware download -> UART/SDIO init -> HTC/WMI/HTT/HIF connect -> service ready/unified ready -> resource config -> rx filter workaround -> debug/LED start.
- Risks:
  - Many fallback chains and hardware-specific branches; regressions can be device- or bus-specific and hard to test broadly.
  - Lifetime coupling is subtle: firmware/board pointers often alias into `struct firmware` blobs and must remain valid until explicit release.
  - Recovery logic mixes atomics, completions, and workqueues; duplicate recovery avoidance is present but race-prone by nature.
  - Several paths tolerate partial failure and continue, so behavior can degrade silently depending on platform data presence.
- Study notes:
  - Read `ath10k_init_hw_params()`, `ath10k_core_probe_fw()`, and `ath10k_core_start()` together; they define the driver’s real initialization contract.
  - Board-name construction (`variant`, BMI/QMI IDs, PCI IDs) is critical for firmware packaging compatibility.
  - `ATH10K_FW_FEATURE_NON_BMI` is a major split point: many pre-boot/OTP/calibration paths are bypassed for externally loaded firmware.
