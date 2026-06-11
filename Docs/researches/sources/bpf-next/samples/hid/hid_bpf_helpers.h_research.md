# Research: sources/bpf-next/samples/hid/hid_bpf_helpers.h

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/hid/hid_bpf_helpers.h`
- Purpose: declares HID-specific BPF kfunc helpers exported to HID-BPF programs.
- Key symbols: `hid_bpf_get_data`, `hid_bpf_attach_prog`, `hid_bpf_allocate_context`, `hid_bpf_release_context`, and `hid_bpf_hw_request`, all marked `__ksym`.
- Dependencies/integration: included by `.bpf.c` programs to call HID subsystem kfuncs from BPF.
- Risks/study notes: purely an ABI header; semantics such as buffer-size verification are enforced by the kernel helper implementations, not visible here.
