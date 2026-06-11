# Research: sources/bpf-next/drivers/media/tuners/tda827x.h

Source group: `group-002241-0395c63f27cb`
Grouped report: `Docs/researches/groups/group-002241-0395c63f27cb_research.md`

## `sources/bpf-next/drivers/media/tuners/tda827x.h`
Purpose: public attach API and callback configuration for TDA827x/TDA827xa. Important symbols/configuration: `struct tda827x_config` provides optional init/sleep callbacks, TDA8290-style LNA configuration and switch address, and an `agcf` callback slot filled by the tuner implementation; `tda827x_attach()` is exported with a Kconfig stub fallback. Dependencies/integration: commonly used by the `tda8290` combo-demod driver shown here. Risks: `agcf` is both input/output style state, since the tuner writes back a function pointer for the demod wrapper to use later. Study notes: the config object is small but bidirectional, which matters when following `tda8290.c`.
