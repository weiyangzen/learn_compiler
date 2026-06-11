# Research: sources/bpf-next/tools/net/ynl/ynl-regen.sh

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/ynl-regen.sh`
- Purpose: regeneration driver for all previously generated YNL kernel/user/UAPI files under a tree.
- Important symbols/config: `TOOL=.../pyynl/ynl_gen_c.py`, `-f` force flag, `-p` search-root override, `git grep` discovery for files containing `/* YNL-GEN ... */`, and recovery of generator arguments from embedded `YNL-GEN` / `YNL-ARG` comments.
- Dependencies: bash, `git`, `sed`, `realpath`, generator script.
- Integration role: keeps checked-in generated files synchronized with their YAML specs and recorded generation mode/options.
- Risks/study notes: parsing depends on exact comment formatting in generated files; timestamp skip logic (`[ $f -nt ${params[0]} ]`) assumes source spec path in the comment is valid relative to `KDIR`.
