# Research: sources/bpf-next/drivers/cxl/core/features.c

Source group: `group-001253-40bdafa203ae`
Grouped report: `Docs/researches/groups/group-001253-40bdafa203ae_research.md`

## `sources/bpf-next/drivers/cxl/core/features.c`
- Provides CXL feature discovery, bulk get/set transport, and FWCTL exposure. `devm_cxl_setup_features()` materializes `struct cxl_features_state`, while `devm_cxl_setup_fwctl()` exposes non-kernel-exclusive features to userspace through `fwctl`.
- Core symbols are the kernel-exclusive UUID list `cxl_exclusive_feats[]`, the feature cache accessor `to_cxlfs()`, the mailbox wrappers `cxl_get_feature()` / `cxl_set_feature()`, and `cxl_feature_info()` for UUID-to-entry lookup. `get_supported_features()` batches `GET_SUPPORTED_FEATURES` reads to respect mailbox payload size.
- FWCTL integration is policy-heavy: `cxlctl_validate_set_features()` checks `feat->flags`, `feat->effects`, and the caller scope before allowing `SET_FEATURE`; `cxlctl_get_supported_features()` scrubs exclusive features by clearing changeability on the returned entries; `cxlctl_set_feature()` rejects exclusive UUIDs outright with `-EPERM`.
- Risks/study notes: `cxl_set_feature()` always forces `CXL_SET_FEAT_FLAG_DATA_SAVED_ACROSS_RESET`, effectively overriding caller intent for that flag; feature-effect validation rejects background commands and any reserved effect bits, so user writeability is intentionally narrower than raw hardware capability; returned supported-feature counts include kernel-exclusive entries even though some are made read-only to userspace.
