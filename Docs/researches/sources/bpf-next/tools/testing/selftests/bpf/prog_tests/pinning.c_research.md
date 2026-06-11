# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pinning.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pinning.c`
- Purpose: broad libbpf map pinning regression test covering auto-pinning, reuse of pinned maps, explicit pin-path changes, cleanup on load failure, custom pin roots, and reuse-by-FD.
- Key symbols/config: `get_map_id()` reads `bpf_map_info.id`; `test_pinning()` works with `test_pinning.bpf.o`/`test_pinning_invalid.bpf.o`, paths under `/sys/fs/bpf`, and `bpf_object_open_opts.pin_root_path = "/sys/fs/bpf/custom"`.
- Dependencies/integration: raw object-file loading APIs (`bpf_object__open_file/load/close`), map pin APIs (`bpf_map__pin`, `bpf_object__pin_maps`, `bpf_object__unpin_maps`, `bpf_map__set_pin_path`, `bpf_map__reuse_fd`), filesystem syscalls (`stat`, `unlink`, `rmdir`).
- Risks/study notes: heavily stateful and filesystem-dependent; cleanup is manual and partial failures matter because the test checks rollback behavior after `-EINVAL` parameter mismatch.
