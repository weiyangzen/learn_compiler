# Research: sources/bpf-next/security/integrity/ima/Makefile

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/Makefile`
- Assembles the IMA subsystem from a fixed core plus feature-gated objects.
- `ima-y` contains the baseline runtime: fs exposure, queueing, init, main hook logic, crypto, API, policy, and templates.
- Optional objects map directly to Kconfig features: appraisal, modsig, kexec, blacklist keyring, asymmetric key measurement, queued key handling, and EFI secure-boot policy.
- Integration role: this is the concrete link between Kconfig and runtime behavior; `obj-$(CONFIG_IMA) += ima.o ima_iint.o` produces the main subsystem and the inode-integrity cache support.
- Study note: `ima_kexec.o` is compiled on `CONFIG_HAVE_IMA_KEXEC`, but some functions inside it are further gated by `CONFIG_IMA_KEXEC`.
