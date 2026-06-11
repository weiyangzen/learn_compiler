# Research: sources/bpf-next/include/crypto/null.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/null.h`
Pure constant header for NULL cipher/hash parameters (`KEY/BLOCK/DIGEST/IV` sizes). Integration role is enabling generic code to reason about no-op algorithms without special-casing sizes. No real logic risk, but it is ABI-defining for null algorithm registrations.
