# Research: sources/bpf-next/include/linux/minmax.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/minmax.h`
Purpose: kernel-safe `min`/`max`/`clamp` macro suite with single-evaluation behavior and compile-time signedness checking.

Important symbols/configuration:
- Internal machinery: `__sign_use`, `__is_nonneg`, `__types_ok`, `__careful_cmp`, and `__careful_clamp` enforce type compatibility while preserving value semantics.
- Public helpers: `min`, `max`, `umin`, `umax`, `min3`, `max3`, `min_t`, `max_t`, `clamp`, `clamp_t`, `clamp_val`, `min_array`, `max_array`, `swap`, `in_range`.
- Legacy “unsafe” helpers remain at bottom: `MIN`, `MAX`, `MIN_T`, `MAX_T`.

Dependencies: build-bug/compiler/type helpers and GNU C features such as `typeof`, statement expressions, and `__UNIQUE_ID`.

Integration role: ubiquitous utility header used across kernel code to avoid common C macro hazards and subtle signed/unsigned bugs.

Risks:
- The safety model is subtle; some mixed signed/unsigned cases are intentionally rejected even when numerically harmless.
- `min_array`/`max_array` require non-empty arrays but cannot enforce that at compile time.
- The documentation explicitly warns not to blindly replace traditional range checks with `in_range()` because overflow behavior differs.

Study notes: this header is mostly metaprogramming. The opening comment explains the design constraints and is worth keeping in mind when deciphering compiler errors from these macros.
