# Research: sources/bpf-next/drivers/hid/bpf/progs/Huion__Dial-2.bpf.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__Dial-2.bpf.c`
Substantial HID-BPF fixup for a Huion Dial 2 tablet that supports “firmware” and “tablet/raw” modes. It rewrites pad/pen/vendor report descriptors depending on a udev firmware ID prefix, disables duplicate mute interfaces when appropriate, and remaps runtime reports from both default-mode and raw-mode vendor streams into sane tablet-pad semantics with dial/button state tracking. Integration role is as a mode-bridging device-specific driver expressed in BPF. Risks/study points: the implementation is highly offset/report-ID specific, keeps state in globals (`last_button_state`, static `button`), and assumes exact vendor protocol variants.
