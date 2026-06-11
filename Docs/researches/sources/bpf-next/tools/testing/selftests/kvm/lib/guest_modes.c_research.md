# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/guest_modes.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/guest_modes.c`
- Purpose: builds the enabled/supported guest-mode matrix and iterates selected modes for multi-mode tests.
- Key symbols: global `guest_modes[]`, `vm_mode_default`, `guest_modes_append_default()`, `for_each_guest_mode()`, `guest_modes_help()`, `guest_modes_cmdline()`.
- Dependencies/integration: architecture-specific branches call `aarch64_get_supported_page_sizes()` or `riscv64_get_satp_mode()` to compute supported modes; tests like `kvm_page_table_test.c` rely on `for_each_guest_mode()`.
- Risks/study notes: mode enablement and support are separate. `guest_modes_cmdline()` disables all defaults on first explicit `-m`, which is important for reading test CLI behavior.
