# Research: sources/binutils-gdb/gprofng/src/Ovw_data.cc

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/Ovw_data.cc`
Implements overview/timeline slice aggregation from `Sample` data. The constructor walks a `DataView`, converts each sample’s `PrUsage` timings into an `Ovw_item`, computes duration, total LWP time, and average LWPs, while `extract_data()` buckets runtime into the fixed LMS display order plus a computed “Leftover” bucket.

`get_totals()` lazily aggregates all slices and caches the result; `sum()` merges another overview’s totals into this one; `get_labels()` returns localized labels for the display buckets. Visible risks: if `sample->get_usage()` returns `NULL`, the code allocates `new PrUsage` and never frees it here, and the comment explicitly warns that the bucket order must stay synchronized with several other files.
