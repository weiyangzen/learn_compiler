# Research: sources/bpf-next/arch/microblaze/lib/udivsi3.S

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/microblaze/lib/udivsi3.S`
Implements `__udivsi3`, the unsigned 32-bit divide helper. Despite the comment wording, the code treats `r5` as dividend and `r6` as divisor based on the equality/ordering checks and subtraction loop.

It saves `r29`-`r31`, handles divide-by-zero and trivial cases, then performs restoring division with `r30` as remainder/modulus state and `r29` as loop count. Integration is compiler runtime support. Risk points: the comments and register naming are confusing, special handling of signed-looking branch conditions is subtle for unsigned comparisons, and divide-by-zero returns `0` rather than trapping.
