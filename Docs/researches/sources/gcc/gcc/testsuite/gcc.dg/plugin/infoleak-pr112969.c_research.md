# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/infoleak-pr112969.c

## Purpose
This regression test addresses PR analyzer/112969, a false positive seen in Linux PTP timestamp configuration handling. It verifies that copying a fully initialized local struct back to userspace after assignment from a persistent device field does not trigger an infoleak warning.

## Important APIs/Data Structures
`struct ifreq` provides the nested `ifr_ifru.ifru_data` user pointer. `struct hwtstamp_config` is the copied configuration record. `struct ice_ptp` and `struct ice_pf` provide the persistent source state. `copy_from_user` and `copy_to_user` are declared as external helpers.

## Control Flow
`ice_ptp_set_ts_config` copies a `config` struct from userspace, mutates `pf->ptp.tstamp_config`, then overwrites the local `config` with the persistent `pf->ptp.tstamp_config` and copies the local back out. The final `config` value should be considered fully initialized because it comes from the struct field, so the annotated `copy_to_user` must not warn.

## Dependencies
The file is largely self-contained and depends only on analyzer support for the usercopy helpers. It does not use the plugin API directly despite living in the plugin tests directory.

## Integration Points
The integration point is the single `dg-bogus` annotation at the final sink. This test exercises interprocedural/state-copy reasoning rather than padding analysis.

## Risks
If the analyzer loses track of whole-struct assignment from `pf->ptp.tstamp_config`, it may treat `config` as partially initialized and regress the false positive. The simplified example also omits initialization of `flags` in the persistent state, so correctness depends on the analyzer recognizing the assignment as a value copy rather than a field-wise unknown merge.

## Test/Build Signals
The only expected signal is successful compilation with `-fanalyzer` and no exposure warning on the final `copy_to_user`. There is no runtime component.

