# Research: sources/bpf-next/samples/bpf/tracex4_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tracex4_user.c`
- Purpose: userspace monitor that periodically dumps objects which have remained allocated for over one second.
- Key pieces: attaches both programs from `argv[0].bpf.o`, then `print_old_objects()` iterates `my_map`, compares each timestamp to `CLOCK_MONOTONIC`, clears the screen, and prints age plus recorded alloc IP.
- Integration/risk/study notes: infinite loop with one-second cadence and no signal handling; it trusts map key/value layout from the BPF side exactly; useful as a sample for reading long-lived allocation state, but not symbolized beyond raw IPs.
