# Research: sources/bpf-next/drivers/hid/bpf/Makefile

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/bpf/Makefile`
Build rules for HID-BPF core. `hid_bpf.o` is composed from `hid_bpf_dispatch.o` and `hid_bpf_struct_ops.o`; selected objects get `-I$(srctree)/tools/lib` to reach libbpf headers. Integration role is limited but important: the Makefile shows the in-kernel HID-BPF runtime is separate from example/user-loaded BPF programs under `progs/`. Risk/study point: no program samples are compiled here; they are source examples/tests, not built into the kernel module from this Makefile.
