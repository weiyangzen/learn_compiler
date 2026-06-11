# Research: sources/bpf-next/tools/testing/selftests/liveupdate/do_kexec.sh

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/liveupdate/do_kexec.sh`
- Purpose: helper script to `kexec -l` and `kexec -e` into a target kernel, optionally with initramfs.
- Key symbols/config: env overrides `KERNEL` and `INITRAMFS`; default kernel `/boot/bzImage`, default initramfs `/boot/initramfs`; `--reuse-cmdline`.
- Dependencies: `kexec` userspace tool and matching boot artifacts.
- Integration role: execution helper for liveupdate tests that need controlled reboot into another kernel image.
- Risks/study notes: `set -e` makes any kexec/load failure fatal. Assumes architecture-specific kernel image path conventions that may vary by distro.
