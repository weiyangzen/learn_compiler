# Research: sources/bpf-next/security/tomoyo/Makefile

Source group: `group-004203-9cd942961e08`
Grouped report: `Docs/researches/groups/group-004203-9cd942961e08_research.md`

## `sources/bpf-next/security/tomoyo/Makefile`

Build rules for the TOMOYO security module, including generation of built-in policy C strings from policy files.

Purpose and integration role:
- Defines the TOMOYO object list and a generated header `builtin-policy.h`.
- Encodes policy files into `static char tomoyo_builtin_*[] __initdata` arrays consumed by TOMOYO initialization code elsewhere.

Important symbols/configuration:
- `obj-y = audit.o common.o ... util.o`: all compiled TOMOYO translation units.
- `targets += builtin-policy.h`: marks generated artifact.
- `quiet_cmd_policy` / `cmd_policy`: shell recipe that reads `profile`, `exception_policy`, `domain_policy`, `manager`, `stat` config files and emits escaped C string literals.
- Input precedence uses `$(firstword $(filter %/$x.conf %/$x.conf.default, $^) /dev/null)`, preferring local `.conf` over source-tree `.conf.default`.
- `ifndef CONFIG_SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING`: only `common.o` depends on generated builtin policy header when insecure builtin mode is off.

Dependencies:
- Relies on policy files under `$(obj)/policy/` or `$(src)/policy/`.
- The Kconfig symbol `CONFIG_SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING` changes whether built-in policy content is compiled into `common.o`.

Risks:
- Header generation is shell/sed-based; malformed policy text or escaping edge cases could affect generated C literals.
- Build output depends on whether policy files exist in the object tree versus source defaults, so reproducibility can vary by build environment.
- Because only `common.o` is forced to depend on the header in the normal case, policy embedding behavior should be traced there before assuming wider rebuild propagation.

Study notes:
- Useful when auditing boot-time built-in policy behavior or reproducing policy image differences between builds.
- The generated arrays are `__initdata`, so they are intended only for early initialization consumption.
