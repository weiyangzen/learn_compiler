# Research: sources/bpf-next/sound/soc/codecs/wm_adsp_fw_find_test.c

Source group: `group-004350-0256d4f36cc2`
Grouped report: `Docs/researches/groups/group-004350-0256d4f36cc2_research.md`

## `sources/bpf-next/sound/soc/codecs/wm_adsp_fw_find_test.c`
- Purpose: KUnit coverage for the firmware filename search/pick logic in `wm_adsp_request_firmware_files()`.
- Important symbols/configuration: `struct wm_adsp_fw_find_test_params` encodes a scenario: device qualifiers, optionality flags, expected selected files, expected search order, and optional simulated directory contents. Static stubs replace `wm_adsp_firmware_request` and `wm_adsp_release_firmware_files`. The large parameter arrays exercise full-search fallback order, system-name/ALSA-prefix qualification, normalization, and real pick behavior against a synthetic directory listing.
- Dependencies: KUnit device/test APIs, static stubs, exported KUnit hooks from `wm_adsp.h`.
- Integration role: Guards the most error-prone non-hardware logic in `wm_adsp.c`: filename construction, normalization, fallback order, and firmware/bin pairing rules.
- Risks: Tests are string-heavy and tightly coupled to exact search ordering; intentional algorithm refactors may require broad fixture updates. `bin_mandatory` is modeled in pick tests but the assertions here only verify requested filenames/results, not downstream power-up rejection.
- Study notes: This file is the best executable spec for `wm_adsp_request_firmware_files()`. The comments around unsupported/odd cases document current policy boundaries.
