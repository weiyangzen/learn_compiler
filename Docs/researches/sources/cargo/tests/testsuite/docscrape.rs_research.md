# Research: sources/cargo/tests/testsuite/docscrape.rs

## Purpose
This file tests `cargo doc -Zrustdoc-scrape-examples`, Cargo's integration with rustdoc's example-scraping workflow. It verifies example discovery, reverse-dependency scanning, workspace and proc-macro edge cases, target-level opt-in/opt-out controls, caching, and how scrape failures are downgraded or propagated.

## Important APIs/Data Structures
- `project()` and synthetic workspaces/examples: create repos where example code usage can be detected in generated docs.
- `p.cargo("doc -Zunstable-options -Zrustdoc-scrape-examples ...")`: exercises the scrape pipeline in baseline, workspace, and `--examples` modes.
- `masquerade_as_nightly_cargo(&["rustdoc-scrape-examples"])`: enables the unstable feature.
- Direct HTML reads such as `target/doc/foo/fn.foo.html` or `struct.Foo.html`: confirm whether scraped examples are actually surfaced in docs.
- Target-level `doc-scrape-examples = true/false`: manifest knobs used to control which libs, bins, or examples participate.
- Warning fixtures around failed scans or dev-dependency requirements: validate Cargo's policy decisions when scraping cannot or should not proceed.

## Control Flow
The file begins with a happy-path scrape of a library referenced by an example, then broadens to non-workspace reexports, build-script-cycle avoidance, complex reverse-dependency graphs, dashed crate names, and per-target configuration. Later tests focus on caching behavior, failure policy, and dev-dependency handling: bad libraries or bad examples should usually emit warnings and still document the crate, while a failing build script should make `cargo doc` and scrape mode fail consistently. The tail of the file proves that only documented targets are scraped and that proc-macro crates avoid the issue captured by `issue_11496`.

## Dependencies
- `crate::prelude::*`.
- `cargo_test_support::{project, str}`.
- Nightly-only gating through `masquerade_as_nightly_cargo`.

## Integration Points
This suite exercises Cargo's doc unit generation, rustdoc scraping invocation, reverse dependency analysis, target configuration parsing, and the interaction between examples, dev-dependencies, and documentation eligibility. The comments explicitly reference `UnitGenerator::create_docscrape_proposals`, so the file is testing a concrete internal policy surface rather than generic rustdoc behavior alone.

## Risks
Example scraping is prone to graph-construction bugs because it inspects reverse dependencies and may need to compile examples under slightly different rules than normal docs. The failure-policy tests show an important UX boundary: Cargo should warn and continue when scraping a specific example fails, but should not mask failures that already make `cargo doc` itself invalid. Cache invalidation is another risk area, since stale scrape results would silently degrade docs quality.

## Test/Build Signals
Signals include `[SCRAPING]` phases in stderr, HTML containing `Examples found in repository`, presence of example source HTML under `doc/src/...`, second runs that become `[FINISHED]` without repeated scrape work, and warnings that precisely identify skipped or failed examples. Hard failures are expected only when the underlying `cargo doc` invocation is itself invalid, such as a panicking build script.
