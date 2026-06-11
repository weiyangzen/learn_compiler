# Research: sources/bpf-next/tools/testing/selftests/drivers/sdsi/sdsi.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/sdsi/sdsi.sh`
Purpose: wrapper that checks Python/pytest availability, reloads `intel_sdsi`, and runs the pytest suite. Important symbols/config: exits with kselftest skip code `77` when prerequisites or module state are unsuitable; runs `python3 -m pytest sdsi_test.py` after `modprobe intel_sdsi`. Dependencies: Python 3, pytest, module load/unload privileges. Integration role: shell entry point bridging kselftest and pytest-based SDSi tests. Risks/study notes: blunt module unload/reload may interfere with concurrent users.
