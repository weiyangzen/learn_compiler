# Research: sources/bpf-next/drivers/char/hw_random/s390-trng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/s390-trng.c`
s390 CPACF TRNG driver that exposes both a misc character device (`/dev/trng`) and a hw_random provider, with per-path byte counters exported via sysfs and debug events through `debugfs`. Core dependencies are CPACF feature detection (`cpacf_query_func(CPACF_PRNO_TRNG)`), the `cpacf_trng()` primitive, and the architecture random counter from `archrandom.h`. Risk/study note: the comments describe registering “with a very high quality value”, but the visible `trng_hwrng_dev` struct does not actually set `.quality`, so advertised entropy quality may not match the intent.
