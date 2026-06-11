# Research: sources/bpf-next/tools/testing/selftests/gpio/gpio-mockup-cdev.c

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-mockup-cdev.c`
- Purpose: generic helper to drive GPIO mockup lines through cdev ABI v1 or v2, either reading input state or holding an output/bias configuration open.
- Important symbols/config: `request_line_v1/v2`, `get_value_v1/v2`, CLI flags `-l`, `-b`, `-s`, `-u`, and `wait_signal()` which keeps an output request alive until killed. It returns line values as process exit codes for read mode.
- Integration/risk/study: used heavily by shell tests to observe propagation between userspace GPIO ABI and debugfs/sysfs mock state. Test semantics rely on process lifetime, so callers commonly background it and kill it later; that makes races and signal handling part of the design.
