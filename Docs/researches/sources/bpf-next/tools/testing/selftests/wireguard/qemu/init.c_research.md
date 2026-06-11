# Research: sources/bpf-next/tools/testing/selftests/wireguard/qemu/init.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/wireguard/qemu/init.c`
- Purpose: PID 1 inside the WireGuard QEMU guest, responsible for bootstrapping the environment, running module selftests and `init.sh`, reporting success, and scanning kmemleak before poweroff.
- Important symbols/config: `poweroff()`, `panic()`, `print_banner()`, `mount_filesystems()`, `kmod_selftests()`, `launch_tests()`, `clear_leaks()`, `check_leaks()`.
- Dependencies: Linux proc/sysfs/debugfs, `/proc/kmsg`, `reboot()`, `/init.sh`, and a success device exposed via kernel cmdline `wg.success=...`.
- Integration role: converts a kernel boot into a deterministic test appliance: mounts required FSes, fakes RNG/time if absent, surfaces module selftest lines, executes the WireGuard namespace script, and writes `"success\n"` to the QEMU result chardev device.
- Risks: `poweroff()` uses `RB_AUTOBOOT`, so semantics depend on guest environment; success-device extraction rewrites the `wg.success=` token in-place and assumes `/dev/...` path length/layout; `sendfile()`-based kmemleak check treats any output as fatal.
- Study notes: signal-free “panic” path is central because this is PID 1; failure handling is intentionally loud and immediate.
