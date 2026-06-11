# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_mod_race.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_mod_race.c`
- Purpose: race reproducer for module lifetime issues around `btf_try_get_module` during module load failure, targeting both ksym and kfunc reference paths.
- Important symbols: `test_bpf_mod_race_config()`, `load_module_thread()`, `test_setup_uffd()`, static `state`, and the `test_config` table for `ksym_race` vs `kfunc_call_race`.
- Dependencies/config: uses `userfaultfd`, `mmap`, fmod_ret injection via `bpf_mod_race.skel.h`, module helpers `load_bpf_testmod()`/`unload_bpf_testmod()`, and two failing skeletons used as the race victims.
- Integration role: deliberately blocks module init in BPF, then attempts a second BPF program load that should fail with `ENXIO` instead of taking a ref on an uninitialized/freed module.
- Risks/study notes: very timing-sensitive but carefully synchronized through `userfaultfd` events and shared state. The cleanup path restores `bpf_testmod`; if that restoration fails, later selftests could cascade.
