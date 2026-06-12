# Research: sources/automake/m4/rmf.m4

## Purpose
`rmf.m4` checks whether the host `rm` accepts empty `-f`/`-rf` forms and publishes a substitution Automake can use to avoid broken invocations on odd platforms.

## Important APIs/Data Structures
- Public internal macro: `_AM_PROG_RM_F`.
- Substituted variable: `am__rm_f_notfound`.

## Control Flow
- The macro attempts `(rm -f && rm -fr && rm -rf)` with no operands.
- If all succeed, `am__rm_f_notfound` stays empty; otherwise it becomes `""`.
- The resulting value is substituted for later makefile use.

## Dependencies
- Depends on an external `rm` implementation and `AC_SUBST`.
- Required by `m4/init.m4`.
- Pure configure-time shell logic.

## Integration Points
- Generated make rules can use the substitution to avoid shells or `rm` variants that mishandle empty argument lists.
- Part of Automake's recent portability hardening around core shell utilities.
- Installed with the rest of the macro set via `m4/local.mk`.

## Risks
- The behavior seems tiny but sits in cleanup paths, so regressions would affect many rules indirectly.
- Empty-argument portability issues are rare on mainstream systems and therefore easy to under-test.
- The chosen fallback representation `""` must stay aligned with make-template consumers.

## Test/Build Signals
- Configure output will contain the substitution even though the macro itself prints no custom message.
- Cleanup rules on pathological `rm` implementations are the real downstream validation.
- It is best tested by inspecting generated make commands on hosts with and without the bug.
