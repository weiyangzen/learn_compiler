# Research: sources/bpf-next/sound/soc/codecs/cs-amp-lib.c

Source group: `group-004274-7ac02a08c3a5`
Grouped report: `Docs/researches/groups/group-004274-7ac02a08c3a5_research.md`

## `sources/bpf-next/sound/soc/codecs/cs-amp-lib.c`
- Purpose: shared Cirrus smart-amp support library for DSP calibration coefficient IO, calibration blob persistence in EFI, vendor speaker-ID lookup, vendor-specific variant-ID parsing, debugfs grouping, and KUnit hook indirection.
- Important symbols/configuration: calibration EFI variables are prioritized via `cs_amp_lib_cal_efivars[]` (HP first, then generic Cirrus); exported APIs are `cs_amp_write_cal_coeffs()`, `cs_amp_read_cal_coeffs()`, `cs_amp_write_ambient_temp()`, `cs_amp_get_efi_calibration_data()`, `cs_amp_set_efi_calibration_data()`, `cs_amp_get_vendor_spkid()`, `cs_amp_devm_get_vendor_specific_variant_id()`, and `cs_amp_create_debugfs()`; EFI access is wrapped by `cs_amp_get_efi_variable()`/`cs_amp_set_efi_variable()` with test-hook redirects; `cs_amp_efi_cal_write_lock` serializes writes.
- Dependencies: EFI runtime services, Cirrus `cs_dsp` coefficient APIs, kernel timekeeping, debugfs, PCI IDs, and the public `sound/cs-amp-lib.h` ABI.
- Integration role: central utility layer for multiple smart-amp drivers, abstracting both firmware-control calibration and persistent/vendor-specific platform metadata. The test hooks exported in namespace `SND_SOC_CS_AMP_LIB` are explicitly designed for `cs-amp-lib-test.c`.
- Risks: `_cs_amp_set_efi_calibration_data()` uses `sizeof(data)` instead of `sizeof(*data)` when reconstructing `count` from a zero-filled EFI blob, which is pointer-size-dependent and likely wrong; `cs_amp_get_cal_efi_buffer()` collapses second-read EFI failures to `-EINVAL` instead of preserving richer status; Dell SSIDExV2 parsing ignores `ssid_device` despite the API contract mentioning PCI SSID context.
- Study notes: the most important logic is in `_cs_amp_get_efi_calibration_data()` and `_cs_amp_set_efi_calibration_data()`, because tests and future drivers will depend on their exact UID/index/fallback/deduplication semantics. The comments above the exported getters/setters are unusually detailed and worth treating as part of the contract.
