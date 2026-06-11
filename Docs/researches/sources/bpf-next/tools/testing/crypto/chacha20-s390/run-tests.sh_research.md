# Research: sources/bpf-next/tools/testing/crypto/chacha20-s390/run-tests.sh

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/crypto/chacha20-s390/run-tests.sh`
- Purpose: helper script to load required crypto modules, run test module repeatedly with multiple sizes, then dump recent `dmesg`.
- Important symbols/configuration: fixed size cases around block boundaries and very large buffers; comment notes `insmod` failure is expected.
- Dependencies: `lsmod`, `rmmod`, `modprobe`, `insmod`, `dmesg`, and the built `test_cipher.ko`.
- Integration role: manual test harness around the module’s init-time self-test behavior.
- Risks: unconditionally removes matching `chacha*` modules; assumes module names and local privileges; log tail length is fixed.
- Study notes: the “expected failure” comment matters: module init returns error by design, so load failure does not imply test failure.
