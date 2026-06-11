# Research: sources/bpf-next/tools/perf/arch/s390/util/machine.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/s390/util/machine.c`
**Purpose:** Adjusts kernel module text start/size for s390 symbol handling. **Key symbols/config:** `arch__fix_module_text_start()` reads `module/<name>/sections/.text`, where `name` is expected in bracketed form, and shrinks module size by the offset between module load address and text segment start. **Dependencies/integration:** uses sysfs helpers and perf symbol/debug plumbing. **Risks/study notes:** assumes the incoming name format matches `/proc/modules` style; adjustment logic is specifically about GOT-at-start layout.
