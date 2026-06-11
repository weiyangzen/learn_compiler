# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/functions.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/functions.sh`
- Purpose: shared shell library for the rcutorture orchestration stack.
- Important symbols: argument validation (`checkarg`), config/boot helpers (`configfrag_*`), timing (`get_starttime*`), QEMU selection and argument generation (`identify_*`, `specify_qemu_*`), logging helpers (`print_bug`, `print_warning`), and `extract_ftrace_from_console`.
- Dependencies/integration: nearly every `kvm*.sh` script sources this file.
- Risks/study notes: this is core infrastructure; changes here cascade widely. Many helpers inspect unquoted strings and shell-expand command output, so input assumptions matter.
