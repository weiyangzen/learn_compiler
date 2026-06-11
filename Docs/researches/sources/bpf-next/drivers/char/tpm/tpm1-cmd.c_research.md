# Research: sources/bpf-next/drivers/char/tpm/tpm1-cmd.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm1-cmd.c`
- Implements TPM1 internal command set: timeouts/durations discovery, startup/selftest, capability reads, PCR read/extend, RNG, save-state suspend support, and bank allocation bootstrap.
- Key symbols: `tpm1_calc_ordinal_duration()`, `tpm1_get_timeouts()`, `tpm1_getcap()`, `tpm1_get_random()`, `tpm1_pcr_read()`, `tpm1_do_selftest()`, `tpm1_pm_suspend()`, `tpm1_auto_startup()`.
- Dependencies: generic transmit/buffer helpers, TPM1 ordinal constants, and `chip->ops` vendor overrides for timeout/duration fixups.
- Integration role: TPM1 half of the generic interface layer and sysfs/eventlog startup plumbing.
- Risks/study notes: code contains several firmware-quirk workarounds, including misreported time units and retry loops around `SaveState`; these branches are important for behavior on older hardware.
