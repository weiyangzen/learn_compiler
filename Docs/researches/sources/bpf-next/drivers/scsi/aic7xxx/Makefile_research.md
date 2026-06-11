# Research: sources/bpf-next/drivers/scsi/aic7xxx/Makefile

Source group: `group-003172-b3b13674a588`
Grouped report: `Docs/researches/groups/group-003172-b3b13674a588_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/Makefile`
Purpose: kbuild orchestration for the `aic7xxx`/`aic79xx` driver family, including generated firmware/register artifacts.

Important symbols/configuration: `obj-$(CONFIG_SCSI_AIC7XXX)` and `obj-$(CONFIG_SCSI_AIC79XX)` assemble family-specific objects; conditional additions gate EISA/PCI support and “pretty print” register decoders; `clean-files` names generated headers/C files; `WARNINGS_BECOME_ERRORS` adds `-Werror`.

Dependencies: generated files from `aicasm`, source `.seq`/`.reg` inputs, and shipped fallback register-printer C files when firmware generation is disabled.

Integration role: this file is the build-time switchboard joining core logic, OS glue, bus front-ends, and generated sequencer/register sources. It also explicitly wires object dependencies on generated headers.

Risks: build correctness depends on config combinations; generated headers are mandatory for many objects, so stale or missing `aicasm` output can break the family. The split between generated and shipped sources is easy to overlook.

Study notes: the most relevant flow is `.seq/.reg` -> `aicasm` -> `*_seq.h`/`*_reg.h`/optional `*_reg_print.c` -> compiled driver objects.
