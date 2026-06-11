# Research: sources/bpf-next/tools/testing/selftests/kvm/include/guest_modes.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/guest_modes.h`
- Purpose: global registry for enabled/supported guest modes across selftests, with `guest_modes[]`, `guest_mode_append()`, and iteration/help/cmdline parsing hooks.
- Dependencies/integration: couples directly to `NUM_VM_MODES` from `kvm_util.h`; tests can centralize mode selection instead of open-coding architecture-specific defaults. Risk/study: `guest_mode_append()` is a GNU statement-expression macro that mutates global state in place.
