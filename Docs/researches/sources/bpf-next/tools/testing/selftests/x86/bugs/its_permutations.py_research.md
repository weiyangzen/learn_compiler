# Research: sources/bpf-next/tools/testing/selftests/x86/bugs/its_permutations.py

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/bugs/its_permutations.py`
- Purpose: boots many kernel-command-line permutations under `virtme-ng` to validate ITS sysfs status interactions with `spectre_v2` and `retbleed`.
- Important symbols/config: `input_options` Cartesian product over ITS/retbleed/spectre_v2 modes; `BOOT_CMD` targets the local `arch/x86/boot/bzImage`; `default_kparam` forces panic-on-warning style boot behavior.
- Dependencies: `vng`, local x86 bzImage, `its_sysfs.py`, Python `subprocess`, runtime system capable of nested boot testing.
- Integration role: broad integration test across kernel boot parameters rather than in-process runtime state; logs colored TAP-ish output and stores aggregate text in `logs.txt`.
- Risks: uses `shell=True` with assembled command strings; no escaping for paths/options; assumes bzImage exists relative to script; synchronous `Popen` loop can be slow and produces a side-effect log file in CWD.
- Study notes: this script treats each boot as one kselftest case and relies on `its_sysfs.py` inside the guest/kernel instance to judge mitigation outcome.
