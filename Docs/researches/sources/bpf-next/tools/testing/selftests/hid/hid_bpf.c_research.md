# Research: sources/bpf-next/tools/testing/selftests/hid/hid_bpf.c

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/hid_bpf.c`
- Purpose: C kselftest harness for HID-BPF, using a synthetic UHID device plus libbpf skeleton to validate struct_ops attachment, input/output/raw request interception, report-descriptor fixups, loop prevention, attach ordering, and detach/re-attach behavior.
- Important symbols/config: fixture `hid_bpf`, `load_programs()`/`LOAD_PROGRAMS`, `detach_bpf()`, and many focused `TEST_F` cases. `struct test_program` drives selective autoload, then the code locates struct_ops maps by stripping the `"hid_"` prefix from program names (`programs[i].name + 4`) and patches the first struct field `hid_id`.
- Integration/risk/study: depends on generated `hid.skel.h`, `hid_common.h`, libbpf, UHID/hidraw kernel support, and matching BPF maps/program names in `progs/hid.c`. Study the lifecycle carefully: open skeleton, enable chosen programs, disable autoattach for maps, `hid__load`, attach struct_ops maps manually, `hid__attach`, then interact through hidraw or `bpf_prog_test_run_opts`.
