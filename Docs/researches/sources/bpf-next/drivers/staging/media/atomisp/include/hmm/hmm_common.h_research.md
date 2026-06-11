# Research: sources/bpf-next/drivers/staging/media/atomisp/include/hmm/hmm_common.h

Source group: `group-003319-cffd7cfeda81`
Grouped report: `Docs/researches/groups/group-003319-cffd7cfeda81_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/include/hmm/hmm_common.h`
- Purpose: tiny macro header providing common null/equality guard macros for HMM code paths.
- Important symbols/configuration: `var_equal_return`, `var_equal_goto`, `var_not_equal_goto`, `check_null_return`, and `check_null_return_void`.
- Dependencies: the macros assume `dev_err(atomisp_dev, ...)` is valid in the including context; that dependency is implicit rather than declared here.
- Integration role: shared defensive-programming layer for HMM/BO code, standardizing early returns and log messages.
- Risks and study notes: error handling is macro-heavy and hides control flow; every macro is coupled to a global-ish `atomisp_dev` symbol, so reuse outside the expected driver context would break; this file is logic-free but ABI-relevant insofar as it shapes failure paths and diagnostics.
