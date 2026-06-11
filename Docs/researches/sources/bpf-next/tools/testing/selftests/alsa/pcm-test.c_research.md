# Research: sources/bpf-next/tools/testing/selftests/alsa/pcm-test.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/alsa/pcm-test.c`
Purpose: enumerates PCM devices, loads default and machine-specific timing configs, and runs playback/capture timing tests in per-card threads. Important symbols are `find_pcms()`, `missing_devices()`, `test_pcm_time()`, `run_time_tests()`, and the config-driven `struct pcm_data`/`struct card_data` lists. Integration role: large integration test spanning ALSA enumeration, sysfs-matched configs, hw/sw parameter programming, and timing verification; risks are hardware/environment sensitivity, coarse timing margins, and parallel execution against devices that may conflict with other system audio activity. Study note: “system” tests report parameter-setting as a separate kselftest result, while default tests only report overall pass/skip/fail.
