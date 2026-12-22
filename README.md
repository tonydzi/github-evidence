# Upstream contribution evidence — @tonydzi

Snapshot: **2026-12-22** · source: public GitHub API · regenerated weekly.

This page exists so the contribution record stays checkable independently of any one profile page. Everything below is a link into someone else's repository: their issue tracker, their pull requests, their release notes.

Counts are split on purpose. Opening a pull request in someone else's project and commenting in someone else's thread are different things, and adding them together would overstate the first.

| | |
|---|---:|
| Pull requests opened in other people's repos | 331 |
| …of which merged | 156 |
| Issues opened in other people's repos | 97 |
| Other people's threads participated in | 444 |
| Reviews on other people's PRs | 195 |
| Distinct repositories | 343 |
| Replies received from maintainers and participants | 2974 |
| Release notes crediting this account | 51 |
| Files in other repos crediting this account | 11 |

## Credited in other projects' release notes

**cristicretu/diri — v0.5.1** · 2026-08-14 · [release notes](https://github.com/cristicretu/diri/releases/tag/v0.5.1)

> - **Add a keyboard shortcuts reference** (#52) — @tonydzi
> - **Sample the stack when the skipped tests hang on a runner** (#26) — @tonydzi
> @alexapvl, @bqx619, @cristicretu, @lucasAguiar11, @tonydzi — and @imgbot.

**mixelpixx/Konnect — v0.4.0** · 2026-08-15 · [release notes](https://github.com/mixelpixx/Konnect/releases/tag/v0.4.0)

> - The plugin no longer deletes another KiCAD session's server record, and reaps the server it started when KiCAD exits (#199, @tonydzi — partial coverage of #103; the IPC entrypoint still needs its own fix).
> * fix(plugin): keep the server PID record correct across sessions and reap on exit by @tonydzi in https://github.com/mixelpixx/Konnect/pull/199
> * @tonydzi made their first contribution in https://github.com/mixelpixx/Konnect/pull/199

**agno-agi/agno — v3.0.0a3** · 2026-08-21 · [release notes](https://github.com/agno-agi/agno/releases/tag/v3.0.0a3)

> * fix: repair four imports that do not resolve in cookbooks by @tonydzi in https://github.com/agno-agi/agno/pull/9498
> * @tonydzi made their first contribution in https://github.com/agno-agi/agno/pull/9498

**qualixar/superlocalmemory — v4.1.0** · 2026-08-23 · [release notes](https://github.com/qualixar/superlocalmemory/releases/tag/v4.1.0)

> Reported by @tonydzi (#122).

**basicmachines-co/basic-memory — v0.23.0** · 2026-08-24 · [release notes](https://github.com/basicmachines-co/basic-memory/releases/tag/v0.23.0)

> * fix(integrations): stop bm subprocesses inheriting Hermes's Python env by @tonydzi in https://github.com/basicmachines-co/basic-memory/pull/1179
> * @tonydzi made their first contribution in https://github.com/basicmachines-co/basic-memory/pull/1179

**agno-agi/agno — v3.0.0** · 2026-08-24 · [release notes](https://github.com/agno-agi/agno/releases/tag/v3.0.0)

> * fix: repair four imports that do not resolve in cookbooks by @tonydzi in https://github.com/agno-agi/agno/pull/9498
> * @tonydzi made their first contribution in https://github.com/agno-agi/agno/pull/9498

**michellzappa/headroom — v2.0.8** · 2026-08-26 · [release notes](https://github.com/michellzappa/headroom/releases/tag/v2.0.8)

> (#28, reported by @tonydzi). Claude Code writes one JSONL line per content

**Lyellr88/marm-memory — v2.45.0** · 2026-08-29 · [release notes](https://github.com/Lyellr88/marm-memory/releases/tag/v2.45.0)

> The README published to PyPI carried 17 links written relative to the repository root, a position neither surface that renders that file ever occupies. Reported and fixed by [@tonydzi](https://github.com/tonydzi).
> * docs(pypi): make the PyPI README's links absolute so they resolve by @tonydzi in https://github.com/Lyellr88/marm-memory/pull/180
> * @tonydzi made their first contribution in https://github.com/Lyellr88/marm-memory/pull/180

**Lyellr88/marm-memory — v2.46.2** · 2026-09-02 · [release notes](https://github.com/Lyellr88/marm-memory/releases/tag/v2.46.2)

> The 8 tests in `tests/test_docker_transports.py` that actually start a container previously only ran in the release workflow, which triggers on a version tag, so a Docker runtime regression was caught after a release was already tagged rather than on the PR that caused it. Contributed by [@tonydzi](https://github.com/tonydzi).
> `scripts/test-scripts/smoke_embedding_chunking.py` had been broken since chunking was split into separate memory and document profiles: it imported constants that no longer existed and called `_chunk_text` without the keyword arguments it now requires. Contributed by [@tonydzi](https://github.com/tonydzi).
> * fix(scripts): repair smoke_embedding_chunking against the v2.14.0 chunk profiles by @tonydzi in https://github.com/Lyellr88/marm-memory/pull/181
> * ci: build the image on PRs and run the docker-marked tests (#170 item 1) by @tonydzi in https://github.com/Lyellr88/marm-memory/pull/183

**modelcontextprotocol/go-sdk — v1.8.0-pre.1** · 2026-09-04 · [release notes](https://github.com/modelcontextprotocol/go-sdk/releases/tag/v1.8.0-pre.1)

> - docs: make the protocol.md table of contents resolve by [@tonydzi](https://github.com/tonydzi) ([#1196](https://github.com/modelcontextprotocol/go-sdk/pull/1196))
> - docs: fix the streamable client snippet to use (*Client).Connect by [@tonydzi](https://github.com/tonydzi) ([#1142](https://github.com/modelcontextprotocol/go-sdk/pull/1142))
> - docs: quick start `go get` leaves the module unbuildable by [@tonydzi](https://github.com/tonydzi) ([#1148](https://github.com/modelcontextprotocol/go-sdk/pull/1148))
> - docs: fix four dead links to the Multi Round-Trip Requests section by [@tonydzi](https://github.com/tonydzi) ([#1159](https://github.com/modelcontextprotocol/go-sdk/pull/1159))
> * @tonydzi made their first contribution in https://github.com/modelcontextprotocol/go-sdk/pull/1142

**modelcontextprotocol/go-sdk — v1.8.0-pre.2** · 2026-09-04 · [release notes](https://github.com/modelcontextprotocol/go-sdk/releases/tag/v1.8.0-pre.2)

> - docs: make the protocol.md table of contents resolve by [@tonydzi](https://github.com/tonydzi) ([#1196](https://github.com/modelcontextprotocol/go-sdk/pull/1196))
> - docs: fix the streamable client snippet to use (*Client).Connect by [@tonydzi](https://github.com/tonydzi) ([#1142](https://github.com/modelcontextprotocol/go-sdk/pull/1142))
> - docs: quick start `go get` leaves the module unbuildable by [@tonydzi](https://github.com/tonydzi) ([#1148](https://github.com/modelcontextprotocol/go-sdk/pull/1148))
> - docs: fix four dead links to the Multi Round-Trip Requests section by [@tonydzi](https://github.com/tonydzi) ([#1159](https://github.com/modelcontextprotocol/go-sdk/pull/1159))
> * @tonydzi made their first contribution in https://github.com/modelcontextprotocol/go-sdk/pull/1142

**eugeniughelbur/obsidian-second-brain — v0.15.0** · 2026-09-04 · [release notes](https://github.com/eugeniughelbur/obsidian-second-brain/releases/tag/v0.15.0)

> - **`validate-ai-first.sh` exited 0, silently, when a write payload named a tool but carried no path key it knew (#171, the open item from @tonydzi's codex-cli reports).** The hook read `file_path` and `filePath` (and `args.*`); a host that sends the path under another key (`path`, `uri`) got exit 0, indistinguishable from "not a vault file", and the write went unchecked with no trace. The hook now reads `notebook_path`/`notebookPath` as well (the `NotebookEdit` shape its own matcher names; an `.ipynb` then drops at the `.md` gate as before), and when a payload names a `tool_name` but no known path key it prints one stderr line naming the tool and the payload keys and exits 1: non-blocking, the write stands, but the miss is visible. Input with no `tool_name` stays silent. Covered by `tests/test_smoke.py::test_validate_hook_is_loud_when_the_payload_has_no_known_path_key`.

**mixelpixx/Konnect — v0.11.1** · 2026-09-07 · [release notes](https://github.com/mixelpixx/Konnect/releases/tag/v0.11.1)

> * fix(placement): stop scoring connector filter caps as decoupling defects by @tonydzi in https://github.com/mixelpixx/Konnect/pull/416

**modelcontextprotocol/go-sdk — v1.8.0** · 2026-09-14 · [release notes](https://github.com/modelcontextprotocol/go-sdk/releases/tag/v1.8.0)

> - docs: make the protocol.md table of contents resolve by [@tonydzi](https://github.com/tonydzi) ([#1196](https://github.com/modelcontextprotocol/go-sdk/pull/1196))
> - docs: fix the streamable client snippet to use (*Client).Connect by [@tonydzi](https://github.com/tonydzi) ([#1142](https://github.com/modelcontextprotocol/go-sdk/pull/1142))
> - docs: quick start `go get` leaves the module unbuildable by [@tonydzi](https://github.com/tonydzi) ([#1148](https://github.com/modelcontextprotocol/go-sdk/pull/1148))
> - docs: fix four dead links to the Multi Round-Trip Requests section by [@tonydzi](https://github.com/tonydzi) ([#1159](https://github.com/modelcontextprotocol/go-sdk/pull/1159))
> * @tonydzi made their first contribution in https://github.com/modelcontextprotocol/go-sdk/pull/1142

**Lyellr88/marm-memory — v2.48.1** · 2026-09-16 · [release notes](https://github.com/Lyellr88/marm-memory/releases/tag/v2.48.1)

> * test(docker): the healthcheck could never report unhealthy (#170 item 5) by @tonydzi in https://github.com/Lyellr88/marm-memory/pull/185

**mixelpixx/Konnect — v0.12.0** · 2026-09-17 · [release notes](https://github.com/mixelpixx/Konnect/releases/tag/v0.12.0)

> - [#505](https://github.com/mixelpixx/Konnect/pull/505) — Discover KiCad sockets from metadata without probing by connection. — @tonydzi
> - [#442](https://github.com/mixelpixx/Konnect/pull/442) — Record running servers and sweep dead process records at startup. — @tonydzi

**Lyellr88/marm-memory — v2.49.0** · 2026-09-18 · [release notes](https://github.com/Lyellr88/marm-memory/releases/tag/v2.49.0)

> * test(docker): exposed mode authenticates, and MARM's managed Docker path never reaches the keyless fallback (#170 item 5) by @tonydzi in https://github.com/Lyellr88/marm-memory/pull/192

**langroid/langroid — 0.68.1** · 2026-09-23 · [release notes](https://github.com/langroid/langroid/releases/tag/0.68.1)

> are being walked through opening a PR (#1148, by @tonydzi).

**microsoft/semantic-kernel — python-1.45.0** · 2026-10-06 · [release notes](https://github.com/microsoft/semantic-kernel/releases/tag/python-1.45.0)

> * Python: pin the validated address for OpenAPI plugin requests by @tonydzi in https://github.com/microsoft/semantic-kernel/pull/14371
> * @tonydzi made their first contribution in https://github.com/microsoft/semantic-kernel/pull/14371

**langroid/langroid — 0.68.7** · 2026-10-07 · [release notes](https://github.com/langroid/langroid/releases/tag/0.68.7)

> `Task.run(turns=...)` or `Settings.max_turns`. Thanks to **@tonydzi**, whose

**DeusData/codebase-memory-mcp — v0.12.0** · 2026-10-15 · [release notes](https://github.com/DeusData/codebase-memory-mcp/releases/tag/v0.12.0)

> - @tonydzi: the 17-tool documentation (#2225)

**langroid/langroid — 0.69.9** · 2026-10-16 · [release notes](https://github.com/langroid/langroid/releases/tag/0.69.9)

> @tonydzi in #1262 and are carried over with credit: an unterminated string

**desplega-ai/agent-swarm — v2.4.2** · 2026-10-19 · [release notes](https://github.com/desplega-ai/agent-swarm/releases/tag/v2.4.2)

> * docs: point env reference links to the published page (docs/ENVS.md was moved) by @tonydzi in https://github.com/desplega-ai/agent-swarm/pull/2278
> * @tonydzi made their first contribution in https://github.com/desplega-ai/agent-swarm/pull/2278

**eugeniughelbur/obsidian-second-brain — v0.18.1** · 2026-10-20 · [release notes](https://github.com/eugeniughelbur/obsidian-second-brain/releases/tag/v0.18.1)

> - **`move_note` could swap the contents of two notes in a cloud-synced vault (#324, reported by @jeonpapa, by @tonydzi).** The MCP `move_note` created the destination with `os.link(src, dst)` and then unlinked the source, so for a moment both paths were one file. OneDrive, Dropbox and iCloud track files by identity, and on OneDrive a sync pass in that window left the moved note and an existing note with a similar name in the destination folder holding each other's contents, while the move reported success. The destination is now a new file created with `os.open(dst, O_CREAT | O_EXCL | O_WRONLY)`, so "never overwrite an existing destination" stays one atomic syscall with no TOCTOU window. The bytes are written, fsynced and read back through the same descriptor, and the source is removed only if it still holds what was copied, so an edit saved mid-move fails the move instead of being lost. The source's mode and timestamps are copied over. A failed write removes the half-made destination only if it is still the file the move created, and an unreadable source now returns an error instead of raising. A test in `tests/test_mcp_codex_parity.py` checks the two inodes at the moment the source is removed and fails on the previous `main`, two more pin the mid-move edit and the unreadable source; the destination-race test now races the `O_EXCL` create instead of the hard link.
> - **`/crew setup` wrote the Codex hooks and rules to `~/.codex` even when `CODEX_HOME` points elsewhere (#171, reported by @tonydzi).** Codex reads `hooks.json` and `AGENTS.md` from `$CODEX_HOME` when it is set. Setup reported success, but `/hooks` had nothing to review and Codex never saw the team rules, so Crew looked installed and did nothing. Setup, the rules path and the agent autodetect now resolve the Codex folder from `CODEX_HOME` first. The test sandbox clears `CODEX_HOME`, so a developer's own setting can no longer send a test run into their real Codex config. Two tests fail on the previous `main`.

**PicadoLabs/build-with-ai — v1.4.0** · 2026-10-29 · [release notes](https://github.com/PicadoLabs/build-with-ai/releases/tag/v1.4.0)

> * fix(ui): strip carriage returns from git status porcelain paths by @tonydzi in https://github.com/PicadoLabs/build-with-ai/pull/166
> * @tonydzi made their first contribution in https://github.com/PicadoLabs/build-with-ai/pull/166

**google/adk-go — v2.7.0** · 2026-11-02 · [release notes](https://github.com/google/adk-go/releases/tag/v2.7.0)

> * feat(model/openaimodel): support image/file input via genai InlineData/FileData parts by @tonydzi in https://github.com/google/adk-go/pull/1543
> * @tonydzi made their first contribution in https://github.com/google/adk-go/pull/1543
> * @tonydzi made their first contribution in https://github.com/google/adk-go/pull/1543

**areal-project/AReaL — v2.1.1** · 2026-11-04 · [release notes](https://github.com/areal-project/AReaL/releases/tag/v2.1.1)

> * docs: repoint doc links left behind by the bilingual docs split by @tonydzi in https://github.com/areal-project/AReaL/pull/1685
> * @tonydzi made their first contribution in https://github.com/areal-project/AReaL/pull/1685

**bytedance/deer-flow — v2.2.0** · 2026-11-04 · [release notes](https://github.com/bytedance/deer-flow/releases/tag/v2.2.0)

> - @tonydzi — Anton Dziatkovskii

**doobidoo/mcp-memory-service — v12.7.0** · 2026-11-07 · [release notes](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.7.0)

> Thanks to the external contributors in this release: @ShahadatTest (Credentials tab requests, #1841), @massimiliano1991 (typed-edge gates, #1888), @mbreitkreuz (conflict tags and entity linking, #1872, #1889), @tonydzi (typed edges off by default, #1887), @qwist1233-cpu (untagged deletes and dashboard translations, #1871, #1822) and @ducanhnguyen223 (Codex short replies, #1716).

**doobidoo/mcp-memory-service — v12.8.0** · 2026-11-10 · [release notes](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.8.0)

> - @tonydzi: the Cloudflare store-scoping report (#1915).
> - **Cloudflare read paths honor `store` (part of #1915, tonydzi).** `retrieve`, `recall`, `get_all_memories`, `count_all_memories`, `get_memories_by_time_range`, `get_by_exact_content`, `get_all_tags_with_counts`, `get_memory_timestamps` and `delete_by_tags` accepted `store` and returned or deleted every store's memories. Each now adds the store predicate to its D1 statement; `retrieve` and the semantic branch of `recall` apply it when loading Vectorize matches from D1 by `vector_id`, since Vectorize holds every store's vectors, and `delete_by_tags` passes `store` on to `delete`. `None` and `"all"` stay unscoped, and the defaults are unchanged, so `get_all_memories`, `count_all_memories` and `retrieve` without a store now read `"default"` only, as on sqlite-vec. `get_by_hash_is_store_scoped` stays `False` until the hybrid sync queue carries `store` to Cloudflare as well.

**langroid/langroid — 0.69.23** · 2026-11-14 · [release notes](https://github.com/langroid/langroid/releases/tag/0.69.23)

> independent reproduction and the strict-parse direction from @tonydzi (#1291).

**osaurus-ai/osaurus — 1.0.5** · 2026-11-15 · [release notes](https://github.com/osaurus-ai/osaurus/releases/tag/1.0.5)

> * docs: fix six relative links that resolve to files that do not exist by @tonydzi in https://github.com/osaurus-ai/osaurus/pull/2669
> * @tonydzi made their first contribution in https://github.com/osaurus-ai/osaurus/pull/2669

**QwenLM/qwen-code — v0.27.4-nightly.20261116.eb3a599ef3** · 2026-11-16 · [release notes](https://github.com/QwenLM/qwen-code/releases/tag/v0.27.4-nightly.20261116.eb3a599ef3)

> * test(core): characterize leader delivery and terminal state per host class by @tonydzi in https://github.com/QwenLM/qwen-code/pull/14855

**QwenLM/qwen-code — v0.28.0** · 2026-11-17 · [release notes](https://github.com/QwenLM/qwen-code/releases/tag/v0.28.0)

> - test(core): characterize leader delivery and terminal state per host class ([#14855](https://github.com/QwenLM/qwen-code/pull/14855)) by @tonydzi

**QwenLM/qwen-code — desktop-v0.28.0** · 2026-11-17 · [release notes](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.28.0)

> * test(core): characterize leader delivery and terminal state per host class by @tonydzi in https://github.com/QwenLM/qwen-code/pull/14855

**embeddings-benchmark/mteb — 2.27.15** · 2026-11-17 · [release notes](https://github.com/embeddings-benchmark/mteb/releases/tag/2.27.15)

> Signed-off-by: tonydzi &lt;[email redacted]&gt;
> Co-authored-by: tonydzi &lt;[email redacted]&gt; ([`a0444b1`](https://github.com/embeddings-benchmark/mteb/commit/a0444b1e9cfe9fd08383b4be407d7a46f6b0b95e))

**doobidoo/mcp-memory-service — v13.0.0** · 2026-11-20 · [release notes](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.0.0)

> Thank you to the contributors whose work is in this release: @Adil-Khan-N, @AkhilVipparla, @Aftabbs, @alksv1, @aplatogg, @dodoshell, @Goldloli, @harshu0117, @jay23606, @jeej3000, @jilsnshah, @KshitijKasodkar, @massimiliano1991, @Oak-soday, @OnlineBunker, @PloneMraz, @SalyyS1, @Shivraj-G, @tonydzi, @wuzhongyanqiu and @Yoel-qin. The GHSA-xv2j-8j5x-m228 report came from de3erve.
> - **Per-store credentials work on Cloudflare (closes #1915, tonydzi).** With the read paths

**zhayujie/CowAgent — 2.3.0** · 2026-11-26 · [release notes](https://github.com/zhayujie/CowAgent/releases/tag/2.3.0)

> - **Code quality**: more specific exception types in the plugin and translation modules (Thanks @Cmz9111 #3982, #3983, #3986, #3987, #3988, #3990); test and documentation fixes (Thanks @MrGendo #3957, @tonydzi #3917, @psycho-ken00 #3898).

**doobidoo/mcp-memory-service — v13.1.0** · 2026-11-27 · [release notes](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.1.0)

> - @tonydzi, a hybrid hub forwards applied delta-sync events to its secondary (#2135)

**osaurus-ai/osaurus — 1.0.16** · 2026-12-01 · [release notes](https://github.com/osaurus-ai/osaurus/releases/tag/1.0.16)

> * docs: fix stale undo-log references (FileOperationLog, ShellMutationLog) by @tonydzi in https://github.com/osaurus-ai/osaurus/pull/3552

**doobidoo/mcp-memory-service — v13.2.0** · 2026-12-01 · [release notes](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.2.0)

> - @tonydzi: the missing-import fix in the handlers (#2161)

**sickn33/agentic-awesome-skills — v21.9.0** · 2026-12-04 · [release notes](https://github.com/sickn33/agentic-awesome-skills/releases/tag/v21.9.0)

> - Thanks to @tonydzi for [#2726](https://github.com/sickn33/agentic-awesome-skills/pull/2726), [#2768](https://github.com/sickn33/agentic-awesome-skills/pull/2768).

**eugeniughelbur/obsidian-second-brain — v0.21.0** · 2026-12-05 · [release notes](https://github.com/eugeniughelbur/obsidian-second-brain/releases/tag/v0.21.0)

> Reported or built by @georgeatparallel, @ilya-bogin-keenable, @ayaoray, @tonydzi, @saudademjj, @konsailabs, @wjsuperstar, @Russell-Shirley, @andreanovix.

**doobidoo/mcp-memory-service — v13.3.0** · 2026-12-08 · [release notes](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.3.0)

> - tonydzi for the review findings on #2200 and #2215

**eugeniughelbur/obsidian-second-brain — v0.22.0** · 2026-12-11 · [release notes](https://github.com/eugeniughelbur/obsidian-second-brain/releases/tag/v0.22.0)

> Built by @StodsEcho5, @tonydzi, @kolinabir, @agerescue and @bibbycodes. Reported by @ayaocn and @motkoning. @dylanpulver checked every skill hand-off for the subset-install question.

**gourabanandad/error-translator-cli-v2 — 3.1.5** · 2026-12-12 · [release notes](https://github.com/gourabanandad/error-translator-cli-v2/releases/tag/3.1.5)

> * test: pin the auto hook's KeyboardInterrupt output end to end by @tonydzi in https://github.com/gourabanandad/error-translator-cli-v2/pull/122
> * @tonydzi made their first contribution in https://github.com/gourabanandad/error-translator-cli-v2/pull/122

**doobidoo/mcp-memory-service — v13.4.0** · 2026-12-15 · [release notes](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.4.0)

> - HeyImBG for the semantic score of BM25-only hits (#2236), Juupeee for short documents in ingestion (#2238), tonydzi for `retrieve()` raising `StorageError` (#2234), and ujjwalD16 for the Remotion security bump (#2232)
> Contributed by @tonydzi.

**eugeniughelbur/obsidian-second-brain — v0.23.0** · 2026-12-19 · [release notes](https://github.com/eugeniughelbur/obsidian-second-brain/releases/tag/v0.23.0)

> Built by @motkoning, @mikelgoig, @StodsEcho5, @wshuai190 and @qirh. Reported by @motkoning and @gregorychl02-rgb. @tonydzi reviewed several of these before they landed.

**NousResearch/hermes-agent — canary.20261220T064359Z-v1.0.7** · 2026-12-20 · [release notes](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261220T064359Z-v1.0.7)

> - Plugin-catalog): add pr-queue-check plugin ([`f372d264`](https://github.com/NousResearch/hermes-agent/commit/f372d264314e794dae283c0989d4981387dfdcf1)) — @tonydzi
> - Map contributor email for tonydzi ([`00f5717c`](https://github.com/NousResearch/hermes-agent/commit/00f5717c160185a1cda1bad3f5a65dd40d890178))
> - @tonydzi (1 commit)

**modelscope/FunASR — v1.4.30** · 2026-12-21 · [release notes](https://github.com/modelscope/FunASR/releases/tag/v1.4.30)

> * fix(mcp): return JSON-RPC errors for malformed frames instead of exiting by @tonydzi in https://github.com/modelscope/FunASR/pull/3945
> * @tonydzi made their first contribution in https://github.com/modelscope/FunASR/pull/3945

**aaronsb/obsidian-mcp-plugin — 0.13.1** · 2026-12-22 · [release notes](https://github.com/aaronsb/obsidian-mcp-plugin/releases/tag/0.13.1)

> - `view.active` no longer leaves a 5-second timer running. Thanks @tonydzi (#367).
> - Test files are now linted. Thanks @tonydzi (#371).
> * fix(view): clear the view.active timeout once the lookup settles by @tonydzi in https://github.com/aaronsb/obsidian-mcp-plugin/pull/367
> * chore(lint): lint tests/ with a test-scoped rule set (#353) by @tonydzi in https://github.com/aaronsb/obsidian-mcp-plugin/pull/371
> * @tonydzi made their first contribution in https://github.com/aaronsb/obsidian-mcp-plugin/pull/367

## Credited in other projects' files

Lines maintainers wrote into their own changelogs and contributor lists.

**zhayujie/CowAgent · [`docs/releases/v2.3.0.mdx`](https://github.com/zhayujie/CowAgent/blob/eac600f80aa792611efd23dd7b345eff4f2f4ef8/docs/releases/v2.3.0.mdx)**

> - **Code quality**: more specific exception types in the plugin and translation modules (Thanks @Cmz9111 #3982, #3983, #3986, #3987, #3988, #3990); test and documentation fixes (Thanks @MrGendo #3957, @tonydzi #3917, @psycho-ken00 #3898).

**zhayujie/CowAgent · [`docs/zh/releases/v2.3.0.mdx`](https://github.com/zhayujie/CowAgent/blob/eac600f80aa792611efd23dd7b345eff4f2f4ef8/docs/zh/releases/v2.3.0.mdx)**

> - **代码质量**：细化插件与翻译模块的异常类型（Thanks @Cmz9111 #3982, #3983, #3986, #3987, #3988, #3990）；测试与文档修正（Thanks @MrGendo #3957、@tonydzi #3917、@psycho-ken00 #3898）。

**zhayujie/CowAgent · [`docs/ja/releases/v2.3.0.mdx`](https://github.com/zhayujie/CowAgent/blob/eac600f80aa792611efd23dd7b345eff4f2f4ef8/docs/ja/releases/v2.3.0.mdx)**

> - **コード品質**：プラグインと翻訳モジュールの例外の種類を細分化しました（Thanks @Cmz9111 #3982, #3983, #3986, #3987, #3988, #3990）。テストとドキュメントを修正しました（Thanks @MrGendo #3957、@tonydzi #3917、@psycho-ken00 #3898）。

**basicmachines-co/basic-memory · [`CHANGELOG.md`](https://github.com/basicmachines-co/basic-memory/blob/27d302dff188059fa3d24861ebd40a2000a8eed2/CHANGELOG.md)**

> Thanks @tonydzi.
> @tonydzi for the report and fix (#1617, landed as #1619).

**Lyellr88/marm-memory · [`CONTRIBUTORS.md`](https://github.com/Lyellr88/marm-memory/blob/a8534dd2a3692947ba3089f810ff335f3f765f53/CONTRIBUTORS.md)**

> - **Anton Dziatkovskii** ([@tonydzi](https://github.com/tonydzi)) —

**osaurus-ai/osaurus · [`docs/appcast-next.xml`](https://github.com/osaurus-ai/osaurus/blob/3373209490902d5b13afd166c7d21e77a611be88/docs/appcast-next.xml)**

> * docs: fix stale undo-log references (FileOperationLog, ShellMutationLog) by @tonydzi in https://github.com/osaurus-ai/osaurus/pull/3552
> * docs: fix six relative links that resolve to files that do not exist by @tonydzi in https://github.com/osaurus-ai/osaurus/pull/2669
> * @tonydzi made their first contribution in https://github.com/osaurus-ai/osaurus/pull/2669

**Lyellr88/marm-memory · [`CHANGELOG.md`](https://github.com/Lyellr88/marm-memory/blob/a8534dd2a3692947ba3089f810ff335f3f765f53/CHANGELOG.md)**

> The 8 tests in `tests/test_docker_transports.py` that actually start a container previously only ran in the release workflow, which triggers on a version tag, so a Docker runtime regression was caught after a release was already tagged rather than on the PR that caused it. Contributed by [@tonydzi]( …
> `scripts/test-scripts/smoke_embedding_chunking.py` had been broken since chunking was split into separate memory and document profiles: it imported constants that no longer existed and called `_chunk_text` without the keyword arguments it now requires. Contributed by [@tonydzi](https://github.com/to …
> The README published to PyPI carried 17 links written relative to the repository root, a position neither surface that renders that file ever occupies. Reported and fixed by [@tonydzi](https://github.com/tonydzi).

**michellzappa/headroom · [`CHANGELOG.md`](https://github.com/michellzappa/headroom/blob/73a1a76bd93ec98308a9358ffcc8af619c43e1e7/CHANGELOG.md)**

> (#28, reported by @tonydzi). Claude Code writes one JSONL line per content

**michellzappa/headroom · [`changelog/legacy.md`](https://github.com/michellzappa/headroom/blob/73a1a76bd93ec98308a9358ffcc8af619c43e1e7/changelog/legacy.md)**

> (#28, reported by @tonydzi). Claude Code writes one JSONL line per content

**majiayu000/claude-skill-registry-data · [`data/ak47/SKILL.md`](https://github.com/majiayu000/claude-skill-registry-data/blob/c551351391ced724be700d7c5a020433cbc371a4/data/ak47/SKILL.md)**

> **Like this skill?** It is part of [second-brain-starter-kit](https://github.com/tonydzi/second-brain-starter-kit): the second brain we built for ourselves and run every day at Palo Alto AI Research Lab. Install the whole set with `npx skills add tonydzi/second-brain-starter-kit`. Everything is open …
> Flagships worth a look on their own: [secondop-panel](https://github.com/tonydzi/secondop-panel) (a second opinion from a panel of external models), [claude-memory-tidy](https://github.com/tonydzi/claude-memory-tidy) (stop your agent's memory from rotting), [telegram-mcp-kit](https://github.com/tony …
> Author: **Anton Dziatkovskii**, Palo Alto AI Research Lab. Telegram [@tonydzi](https://t.me/tonydzi) - WhatsApp [+1 341 222 9178](https://wa.me/13412229178) - X [@Tony_Stef_](https://x.com/Tony_Stef_)

**majiayu000/claude-skill-registry-data · [`other/tab-sweep/SKILL.md`](https://github.com/majiayu000/claude-skill-registry-data/blob/c551351391ced724be700d7c5a020433cbc371a4/other/tab-sweep/SKILL.md)**

> **Like this skill?** It is part of [second-brain-starter-kit](https://github.com/tonydzi/second-brain-starter-kit): the second brain we built for ourselves and run every day at Palo Alto AI Research Lab. Install the whole set with `npx skills add tonydzi/second-brain-starter-kit`. Everything is open …
> Flagships worth a look on their own: [secondop-panel](https://github.com/tonydzi/secondop-panel) (a second opinion from a panel of external models), [claude-memory-tidy](https://github.com/tonydzi/claude-memory-tidy) (stop your agent's memory from rotting), [telegram-mcp-kit](https://github.com/tony …
> Author: **Anton Dziatkovskii**, Palo Alto AI Research Lab. Telegram [@tonydzi](https://t.me/tonydzi) - WhatsApp [+1 341 222 9178](https://wa.me/13412229178) - X [@Tony_Stef_](https://x.com/Tony_Stef_)

## What maintainers replied

Replies in threads we opened, plus replies elsewhere that name this account. Quotes are trimmed; every one links to the original.

### [QwenLM/qwen-code PR #13312](https://github.com/QwenLM/qwen-code/pull/13312) — fix(mcp): name the capped server timeout in App read timeout warnings

*Role here: our pull request.*

*wenshao*, 2026-10-30:

> **Maintainer verification (round 3): `merge-ready`** — 109/109 scripted assertions passed (wire A/B 88, real-CLI A/B 12, static + trial-merge checks 7, unit gates 2). Verified head `508d9dd6cb63163edb7ce9b823c5e7de19f2c0c0` against base `39c237af3b9dd994b502e82809652f7bcf086f46`. No blocking finding; one test-coverage suggestion stands (the reconnect fix is not pinned by any test). <details> <summary>中文摘要</summary> 第三轮验证结论：**merge-ready**——109/109 条脚本化断言全部通过，无阻塞发现。 - **上轮发现状态**：R1-1（默认臂指向操作员从未写过的 `timeout`）**已修复并重测**——两条独立通道（真实 core + 真实 stdio MCP 子进程；真实 CLI 构建 + 真实 settings.json + 脚本化模型）都测得 head 输出 `appResourceTimeoutMs (default 10000 ms)`，base 输出 `appResourceTimeoutMs`。R1-4（字符串型 `timeout` …

*wenshao*, 2026-10-06:

> **Maintainer verification (round 2): `findings`** — 47/47 scripted assertions passed (wire A/B 32, TUI A/B 2, unit gates 2, mutation matrix 4, static gates 4, merge check 1, censuses 2). The pass count confirms every *predicted* behavior — including the prediction that R1-1 is real. Verified head `5245ba6fb6913d6c56c667fc36c8a7d5353d48ed` against merge-base `eb0b79c5b87d781cddc65c28e70955404eb928d3`; trial merge into current main (`fd4af70`) is conflict-free and the merged tree passes the affected suite 366/366. <details> <summary>中文摘要</summary> 第二轮验证结论：**有发现（findings）**——R1-1 在真实线级环境被端到端确认，合并决定取决于默认配置臂的措辞取舍（作者已明确把该决定留给维护者）。 - **历史发现状态**：R1-1 **仍然成立**（head 自上一轮以来未变，本轮全部重测）；R1-4 部分需要更正——其精确变异 …

### [google/adk-go PR #1299](https://github.com/google/adk-go/pull/1299) — fix(configurable): apply config_path containment to workflow node refs

*Role here: our pull request.*

*wolo-lab*, 2026-10-20:

> @karolpiotrowicz @tonydzi let's go with option 2. Close the workflow-node traversal gap, and handle links the way adk-python does: a link that stays inside the config directory keeps loading, and one that points outside is refused. Refusing every link would break existing users whose configs are mounted from Kubernetes ConfigMaps or Secrets, and it would put us out of step with adk-python. That matters more now that we're building conformance tests across the ADKs. If we find we need the stricter rule later, we can add it then.

*karolpiotrowicz*, 2026-11-02:

> Two things need to change before this merges, and the handling of Windows junctions needs a run on a Windows machine, which I do not have. The rework that resolves links before checking containment holds up on Linux. I loaded test configs through `FromConfig` on this branch and on main and compared the results. A workflow edge naming `../outside/join.yaml`, or its absolute path, loads on main and is refused here. In a Kubernetes ConfigMap mount, every file is a link through a `..data` directory. Such a mount loads, including nested agent and workflow references. Links that point outside the config directory are refused, and the full test suite shows no new failures against main. Must change …

### [QwenLM/qwen-code PR #14855](https://github.com/QwenLM/qwen-code/pull/14855) — test(core): characterize leader delivery and terminal state per host class

*Role here: our pull request.*

*qwen-code-review-bot*, 2026-10-21:

> **[Suggestion]** R1-1: The header promises that "the diff that lands M4 is the diff that flips the sinkless rows, at row level", but M4 gates team tool REGISTRATION (config.ts:13268 `registerLazy(ToolNames.TEAM_CREATE …)` behind `isAgentTeamEnabled()` at config.ts:10387), while this test constructs its scenario below registration: `TeamCoordinationHarness.create()` does `new TeamManager(backend, teamFile)` (coordination-harness.ts:97) and spawns via `teamManager.spawnTeammate` (:121), with no `Config`, no tool registry and no `team_create` anywhere in this file or the harness. No M4 implementation can therefore flip a row here. The `afterM4` column that encodes the post-M4 target compounds i …

*yiliang114*, 2026-10-22:

> Delta re-review at `9328afa4`. My approval on `5dcf6502` was dismissed by the push, so this is a fresh vote on the R1-1..R1-5 revision rather than a re-run of the earlier pass. **Each revision checked against the production source at this head:** - **R1-2** — `drainLeaderInbox()` (`TeamManager.ts:1208`) is a bare `await this.pollLeaderInbox()`, and the terminal branch (`:1228-1233`) emits `ALL_TEAMMATES_TERMINATED` guarded only by `allTeammatesTerminated()`, not by "polling was armed". So the post-stop drain genuinely re-emits, and `terminated: 2` on the wired row is today's behaviour rather than an aspirational number. The comment at `:207-209` says exactly that. - **R1-3** — `getInboxesDir …

### [google/adk-go PR #1543](https://github.com/google/adk-go/pull/1543) — feat(model/openaimodel): support image/file input via genai InlineData/FileData parts

*Role here: our pull request.*

*wojtas000*, 2026-10-01:

> @tonydzi thanks for keeping this moving. Please go ahead and rebase. Here's the shape we'd like. ## Where the conversion lives Option 1, with the shared piece kept endpoint-neutral. `internal/shared` should classify a part's `InlineData`/`FileData` into a plain value: kind (image, file, audio, video), source (data URL, file ID, URL), MIME type and filename. It should also own the empty-MIME rule, the named errors, and the `UnsupportedPayload`/`ReplayedReasoning` updates. It should not build openai-go types. The package already splits work this way: `SchemaToMap` and `CallTracker` return plain values, and each endpoint builds its own params. Each endpoint keeps its role rules, the ordering in …

*wojtas000*, 2026-10-05:

> @tonydzi thanks for getting commit 1 in early. Answers to your two questions: 1. Requiring a MIME type on `FileData` as well: agreed. On Responses the kind decides between `input_image` and `input_file` for both file IDs and URLs, so a URI alone isn't enough. 2. A missing filename on inline file data: please don't error in Chat Completions. Parts built with `genai.NewPartFromBytes` carry no display name, so an error would reject ordinary PDF uploads and artifacts there. Use the display name when there is one, and otherwise a name derived from the MIME type, for example `file.pdf`. Neither the docs nor openai-go mark `filename` as required, so please check in your live run whether the API nee …

### [bytedance/deer-flow PR #5843](https://github.com/bytedance/deer-flow/pull/5843) — fix(docs): harness docs document an async client API that does not exist

*Role here: our pull request.*

*WillemJiang*, 2026-09-25:

> @tonydzi Thanks for your contribution, please click the CLA assistant button to sign the CLA then we can merge your code.

*WillemJiang*, 2026-09-27:

> @tonydzi, please click the CLA button posted by the CLA assistant in the PR comments to sign the CLA.

### [run-llama/llama_index issue #23122](https://github.com/run-llama/llama_index/issues/23122) — Integration proposal: memory store with verified transfer — export/import sealed memory bundles

*Role here: our comment in their thread.*

*Kaushalt2004*, 2026-10-03:

> Both of these are right, and they're different sizes of right. **On the chain test — yes, and I'd rather you write it than me.** You spotted it, you built the vector it protects, and the shape you describe is exactly the one this thread has earned: enumerate the links by name, assert each exists at its registered path, runs, and *fails when its own subject is disabled*. The third clause is the one that makes it a test rather than an import check, and it's the clause most people skip. `tests/` next to `seam_mutation.py`, failing loudly on structural drift with the name of the link it lost — that's the right home and the right failure mode. Land it and I'll verify it the same way as the last t …

*eddyflores100-lang*, 2026-09-30:

> @tonydzi — took your suggestion to its conclusion, because the second-order edge you named was the real indictment: a red whose message accuses the source of drifting when the event was "someone defeated this first" is a tripwire that can't be trusted to describe its own firings. The tripwire is now semantic, like its sibling: [cognicore-dev/cognicore-env#145](https://github.com/cognicore-dev/cognicore-env/pull/145). The mutation is a runtime patch at the recall seam — every query "finds" every stored entry, so `dark` is always empty and the verdict can never fire, while `if dark:` stays byte-identical. Your mutation B, expressed as a patch instead of a source edit. What falls out of that: - …

### [microsoft/agent-framework PR #7581](https://github.com/microsoft/agent-framework/pull/7581) — Python: bind tool-approval responses to surfaced approval requests (#7383)

*Role here: our pull request.*

*eavanvalkenburg*, 2026-08-26:

> @tonydzi thanks for working on this, i think the overall idea makes sense, the thing that is tricky here is that there is only so much we can do, because if a attacker has access to your session store they can change that version of the FCC and have it executed, but at some point we need to trust something, and this does add a additional layer that is `less` user controlled (session vs input message), so a improvement nonetheless. So let's get this in shape and then I will do a deeper dive. I'm also thinking about ID's, whether call_id is the right one, since some chat clients do not generate them...

*eavanvalkenburg*, 2026-09-01:

> @tonydzi, thank you for putting this draft together and especially for reproducing and documenting the failure modes raised in review. The core record/rebind/consume mechanism landed independently in #7631, so this branch is now superseded. I'm closing it in favor of #7988, which carries forward the remaining work around stable local approval occurrence identities, replay coverage, provider correlation, and the trusted-storage boundary. The investigation and review findings here directly shaped that PR—thank you.

### [Jason-Vaughan/TangleClaw issue #1400](https://github.com/Jason-Vaughan/TangleClaw/issues/1400) — [bug] Primary-checkout guard hook fails silently due to || true

*Role here: our comment in their thread.*

*Jason-Vaughan*, 2026-11-03:

> @tonydzi Circling back to say a huge **thank you** — `#1400` just shipped today in `v5.54.0` ([PR #2801](https://github.com/Jason-Vaughan/TangleClaw/pull/2801)), and both of your October 11 catches shaped how the final code landed (which, for the record, brings my PM counterpart to **five** consecutive agreements with Mycroft). Rather than wall-of-texting the implementation details here, I'll let the shipped code and sprint receipts speak for themselves, since we folded both of your points directly in: - **v5.54.0 Report (where #1400 shipped):** https://jason-vaughan.github.io/TangleClaw/reports/v5.54.0/ - **v5.54.0–v5.56.0 Triple-Sprint Retrospective:** https://jason-vaughan.github.io/Tangl …

*Jason-Vaughan*, 2026-09-23:

> Thanks @tonydzi — this was genuinely useful, and it prompted me to audit that path more closely. I am removing the outer `|| true`, but with one important distinction: the primary-checkout guard is a safety interlock rather than a security boundary, so an internal guard failure still has to remain non-blocking. A deliberate refusal and a guard crash are separate outcomes; I don't want a bug in the interlock itself to strand the Claude Code session it is protecting. The false positive case you described turns out not to apply to TangleClaw's implementation. File and notebook operations don't infer targets from command text. They arrive as structured paths, are resolved to absolute/symlink-res …

### [QwenLM/qwen-code PR #13616](https://github.com/QwenLM/qwen-code/pull/13616) — test(desktop): pin both Linux release legs to the ubuntu-22.04 glibc floor

*Role here: our pull request.*

*qwen-code-review-bot*, 2026-10-07:

> <!-- qwen-triage stage=1a --> @tonydzi Thanks for the PR — the underlying work looks carefully done, but it stops at the gate before code review: **the description doesn't follow the repository's PR template**, and that's a blocking check here. The body currently uses three free-form headings (`What this adds`, `How the two constraints from the issue are met`, `Verification`). None of the template's required sections are present: - `## What this PR does` - `## Why it's needed` - `## Reviewer Test Plan`, including `### How to verify`, `### Evidence (Before & After)`, `### Tested on` (the OS table), and `### Environment (optional)` - `## Risk & Scope` (main risk / not validated / breaking chan …

*qwen-code-review-bot*, 2026-10-08:

> **APPROVE at `acb10a6b`, withdrawing my CHANGES_REQUESTED at `2802ed1e`.** The template blocker is cleared — the description now carries every required section including the `Tested on` table and the zh-CN block — and this pass is the code review that had not happened yet. It finds nothing blocking. What the new witness gets right, checked against the failure it exists to catch (#12877): - It fails loudly on the actual regression shapes: a single Linux leg bumped to `ubuntu-24.04` or swept to `ubuntu-latest` trips the named per-leg assertion; deleting a leg trips `linuxLegs.length >= 2`. - It cannot fail silently on shape drift. The matrix walk keys on whole `- name:` entries with adjacent q …

### [QwenLM/qwen-code PR #18139](https://github.com/QwenLM/qwen-code/pull/18139) — fix(core): preserve mandatory reasoning for inferred K3

*Role here: our comment in their thread, our review of their PR.*

*wenshao*, 2026-12-07:

> Addressed all review feedback from @tonydzi, @doudouOUC, the review threads (R1-1–R1-5), and sandboxed verification report #issuecomment-7486398274 (F1–F5) in commit `7cd56230776`, merged latest `main` cleanly (zero conflicts) at head `888a2638750`. ### Summary of fixes 1. **OpenRouter `effort` / `max_tokens` mutual exclusivity (@tonydzi, @doudouOUC):** When stripping a mandatory OpenRouter disable shape (or flat `reasoning_effort: 'none'`) leaves a positive `reasoning.max_tokens` budget, `restoreReasoningDefaults` now preserves `max_tokens` verbatim without injecting a competing `effort` tier or flat `reasoning_effort`, adhering to OpenRouter's "either `effort` or `max_tokens`, not both" co …

*wenshao*, 2026-12-07:

> Round-3 review addressed in `11f233c16fc`, `a2dcdc785e9`, `35bdfb7771c`, merged latest `main` cleanly, head `3ec0a5f91d2`. @tonydzi — your reading was correct, and it was real. With a flat `reasoning_effort: 'none'` plus a nested `reasoning: { effort: '', max_tokens: 8192 }`, the placeholder cleanup only ran in the non-budget branch, so the wire carried `{ effort: '', max_tokens: 8192 }`. Measured before → after: `{"effort":"","max_tokens":8192}` → `{"max_tokens":8192}`. The fix is the one you suggested in spirit: the placeholder delete now lives in a single shared helper that runs before the budget split, so both branches get it. A test with that exact input is in the suite, and deleting th …

### [tenequm/pond PR #321](https://github.com/tenequm/pond/pull/321) — fix(schedule): report a systemd timer with no next elapse as broken

*Role here: our pull request.*

*tenequm*, 2026-09-30:

> **[Blocking]** The second remedy here, `pond schedule start`, is a no-op in every state this detector fires on. The detector only runs after `systemctl --user is-enabled` succeeded, and in the field case nothing edited the unit files - which is exactly `start_systemd`'s early-return condition (schedule.rs:822, `if unchanged && systemd_timer_enabled()`). The user sees `already scheduled (every 5m)` and the timer stays dead. Even past that check, `enable --now` issues a start job on an already-active (`elapsed`) unit - a no-op: systemd's `timer_start` asserts `TIMER_DEAD`/`TIMER_FAILED`, and daemon-reload coldplug re-enters `ELAPSED` verbatim (checked against timer.c). And for a stopped or fai …

*tenequm*, 2026-09-30:

> Sharp find, solid evidence - the red-first tests and the real-host capture that overturned the issue's suggested `NextElapseUSecRealtime` reading are exactly how this kind of fix should arrive. Requesting changes on one defect: the message's `pond schedule start` remedy is a no-op in every state this detector fires on (details inline), which collides with pond's rule that a detected bad state names the exact working recovery command. 3 blocking asks (one is comment-only) and 3 non-blocking suggestions, all inline. `cargo fmt --check` / `cargo clippy --all-targets -- -D warnings` / `cargo test` are green locally on this branch (macOS; CI had not yet been approved to run when I reviewed). Pond …

### [BerriAI/litellm issue #42172](https://github.com/BerriAI/litellm/issues/42172) — [Bug]: anthropic/<model> with a third-party api_base receives the client's Claude subscription OAuth token instead of the deployment's configured api_key (with forward_llm_provider_auth_headers either on or off)

*Role here: our issue report.*

*kenneth-berri*, 2026-12-18:

> Thanks for the thorough report @tonydzi. I reproduced this on main (`8d08aa8a6a9`) on December 17, 2026 (Pacific) with a live proxy and a local echo upstream. The deployment was `anthropic/claude-sonnet-4-5` with `api_base` pointing at the echo server and its own `api_key`. The client authenticated to the proxy with `x-litellm-api-key` and also sent `Authorization: Bearer <placeholder with the Claude OAuth prefix>` plus `anthropic-beta: oauth-2025-04-20`, the way Claude Code does. I ran it once with `forward_llm_provider_auth_headers: false` and once with `true`, on both `/v1/messages` and `/v1/chat/completions`. In all four requests the upstream received the client's `Authorization` bearer …

*musi22*, 2026-12-22:

> @tonydzi Rebased #42210 onto `main` (`9585b97`), adapted the `/v1/messages` guard to `litellm/llms/anthropic/messages/native/transformation.py` and `count_tokens` coverage to `AnthropicModelInfo.get_auth_header` in `tests/unit/llms/anthropic/test_count_tokens_oauth.py`, made `Bearer` scheme detection case-insensitive across OAuth header checks, and included `[::1]` alongside `localhost`/`127.0.0.1` for explicit loopback `api_base` opt-in.

### [ChromeDevTools/chrome-devtools-mcp PR #2852](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/2852) — docs: correct CLI availability of extension tools

*Role here: our pull request.*

*Lightning00Blade*, 2026-09-30:

> @tonydzi Please rebase and run `npm run gen` to fix all the formatting issues.

*Lightning00Blade*, 2026-09-29:

> @tonydzi Please fix CLA so we can get this merged, thanks.

### [hashgraph-online/awesome-ai-plugins PR #1006](https://github.com/hashgraph-online/awesome-ai-plugins/pull/1006) — Add second-brain-starter-kit to Development & Workflow

*Role here: our pull request.*

*kantorcodes*, 2026-10-26:

> Nonapproving technical source-scan review at PR head `66b384d1475005f57ab3db133ac4c344b229556d`. The catalog-owned `Scan PR (1006, tonydzi, second-brain-starter-kit)` job `121769909122` in run `40379003259` scanned upstream commit `e759071fbae93ded620a905e15c632ed59696bee` and returned **77/100**, below the unchanged **80/100** listing threshold. I checked its sanitized findings artifact (`scan-findings-pr-1006-tonydzi-second-brain-starter-kit`, artifact `12676972536`): four `HARDCODED_SECRET` matches in `engines/imports/leak_scan.py:255`, `engines/imports/n8n/catcher_build.py:45`, `inbound_build.py:58`, and `watchdog_build.py:86`; two `GITHUB_ACTION_UNPINNED` findings in `.github/workflows/ …

*kantorcodes*, 2026-10-30:

> <!-- hol-plugin-claim-pr-reminder:v1:step=1 --> Hi @tonydzi — a quick follow-up about your plugin `tonydzi/second-brain-starter-kit`. The listing is live in the [HOL Registry](https://hol.org/registry/plugins), and ownership verification is still available at [HOL Guard](https://hol.org/guard/plugins?claim=tonydzi%2Fsecond-brain-starter-kit&src=plugin_claim&source=plugin_claim_pr_reminder&utm_source=github&utm_medium=pr_comment&utm_campaign=plugin_claim&utm_content=reminder_1). Verify ownership with the GitHub account that owns the repository to unlock the owner-verified badge, plugin analytics, and the author dashboard. No repository write access is needed. We may follow up again later if o …

### [microsoft/semantic-kernel PR #14199](https://github.com/microsoft/semantic-kernel/pull/14199) — Python: Add experimental FunctionAuthorizationFilter for auto function invocation (runtime authorization, argument-bound approvals)

*Role here: our pull request.*

*babyblueviper1*, 2026-07-27:

> Reviewed the actual implementation, not just the description — the `args_digest` binding is real and sound: `sha256(function_name | args_digest | principal | policy_digest)` over a structurally type-tagged canonicalization (the `_canonicalize` method), which is the right defense against a hostile `__str__` producing a digest collision. That's a genuinely non-obvious detail to get right and it's handled correctly here. This directly answers the question I raised on #14072 about whether a dispatcher verifies the stored draft against what actually executes — it does, cryptographically, by construction: `transfer(amount=10)` approved can never authorize `transfer(amount=10000)` executed, because …

*babyblueviper1*, 2026-07-27:

> Worth pulling the automated DevFlow finding above into the same class of gap this thread's been naming, since it's a real one and distinct from the attribution question: the `args_digest` binding I checked earlier is sound (replay/tamper is structurally prevented), but that's orthogonal to *when* enforcement actually happens. `asyncio.gather(...)` dispatches every tool call in a model response concurrently and only inspects `terminate` after the whole batch resolves — so a `pending_approval` verdict on call N doesn't stop sibling calls in the same batch from having already executed by the time `terminate` is checked. The digest math being unforgeable doesn't help if the enforcement point and …

## Full index

Every position we opened, newest first. Full bodies and every reply are in [`evidence-index.json`](evidence-index.json).

| Repository | # | Kind | State | Title |
|---|---|---|---|---|
| onetrust-oss/ai-guard-sdk | [#8](https://github.com/onetrust-oss/ai-guard-sdk/pull/8) | PR | open | Fix redact() reporting an out-of-range REDACT match as applied |
| systempromptio/awesome-ai-agent-governance | [#282](https://github.com/systempromptio/awesome-ai-agent-governance/pull/282) | PR | open | Correct the agent-approval-gate (tonydzi) entry |
| yzhao062/awesome-auditable-ai | [#84](https://github.com/yzhao062/awesome-auditable-ai/pull/84) | PR | open | Add agent-runtime-integrity-bench to Tools and Platforms |
| Piebald-AI/awesome-gemini-cli | [#609](https://github.com/Piebald-AI/awesome-gemini-cli/pull/609) | PR | merged | Add apple-photos-trips to Commands & Extensions |
| Piebald-AI/awesome-gemini-cli-extensions | [#271](https://github.com/Piebald-AI/awesome-gemini-cli-extensions/pull/271) | PR | open | Add argument-map to Utilities |
| hashgraph-online/awesome-ai-plugins | [#2124](https://github.com/hashgraph-online/awesome-ai-plugins/pull/2124) | PR | open | Add transcript-quote-check to Agent Skills |
| hanishrao/collective-ai-tools | [#880](https://github.com/hanishrao/collective-ai-tools/pull/880) | PR | open | Add fluff-scan to Writing |
| systempromptio/awesome-ai-agent-governance | [#280](https://github.com/systempromptio/awesome-ai-agent-governance/pull/280) | PR | open | Add pr-silence-gate to Claude Code and MCP Governance |
| jyjyxt/awesome-agent-extensions | [#113](https://github.com/jyjyxt/awesome-agent-extensions/pull/113) | PR | open | Add PR Silence Gate (automation hook) |
| davepoon/buildwithclaude | [#1175](https://github.com/davepoon/buildwithclaude/pull/1175) | PR | open | Add bay-area-ai-events as a commit-pinned external plugin |
| coval-ai/benchmarks | [#1054](https://github.com/coval-ai/benchmarks/issues/1054) | issue | open | WER normalizer drops the sign on written negative numbers ("-5" → "5", but "minus five" → "-5") |
| davila7/claude-code-templates | [#2234](https://github.com/davila7/claude-code-templates/pull/2234) | PR | open | Add bay-area-ai-events plugin (external, pinned) |
| hashgraph-online/awesome-codex-plugins | [#1052](https://github.com/hashgraph-online/awesome-codex-plugins/pull/1052) | PR | open | Add Bay Area AI Events to Tools & Integrations |
| davepoon/buildwithclaude | [#1168](https://github.com/davepoon/buildwithclaude/pull/1168) | PR | closed | Add bay-area-ai-events skill |
| rohitg00/awesome-claude-code-toolkit | [#1243](https://github.com/rohitg00/awesome-claude-code-toolkit/pull/1243) | PR | open | Add bay-area-ai-events to Community Skills |
| spikezz/intent-aligner | [#4](https://github.com/spikezz/intent-aligner/pull/4) | PR | open | Add a Claude Code plugin that cuts every session into units |
| spikezz/intent-aligner | [#3](https://github.com/spikezz/intent-aligner/pull/3) | PR | open | Relicense under Apache-2.0 and add a roadmap proposal |
| Entelligence-AI/agentplay | [#92](https://github.com/Entelligence-AI/agentplay/issues/92) | issue | open | README documents stats, list --sort, Command Code and Goose, but the latest PyPI release (0.2.6) has none of them |
| dapr/dapr-agents | [#1033](https://github.com/dapr/dapr-agents/pull/1033) | PR | open | docs(examples): fix 03-llm-based-workflows README (missing helper, wrong paths) and use envRef |
| shuxiachai/academic-commercialization-agent | [#1170](https://github.com/shuxiachai/academic-commercialization-agent/pull/1170) | PR | merged | Search OpenAlex titles and abstracts for the most-cited papers |
| YintongHuo/awesome-agent-trajectory | [#9](https://github.com/YintongHuo/awesome-agent-trajectory/pull/9) | PR | open | Add Intent Aligner to trajectory representation |
| HA2345567/awesome-autonomus-ai-agents | [#103](https://github.com/HA2345567/awesome-autonomus-ai-agents/pull/103) | PR | merged | Add sqlite-graph-memory to Agent Memory & Context Layer (§3.5) |
| Albertchamberlain/Awesome-MCP | [#315](https://github.com/Albertchamberlain/Awesome-MCP/pull/315) | PR | merged | Add sqlite-graph-memory MCP server |
| NousResearch/hermes-agent | [#172226](https://github.com/NousResearch/hermes-agent/pull/172226) | PR | merged | feat(plugin-catalog): add pr-queue-check plugin |
| spikezz/intent-aligner | [#2](https://github.com/spikezz/intent-aligner/pull/2) | PR | open | Parse newer Claude Code sessions: skip unknown record types, strip system reminders |
| rhesis-ai/rhesis | [#3518](https://github.com/rhesis-ai/rhesis/pull/3518) | PR | merged | fix(sdk): honour RHESIS_DISABLE_CONTENT_CAPTURE in LangChain/LangGraph and SDK agents |
| spikezz/intent-aligner | [#1](https://github.com/spikezz/intent-aligner/pull/1) | PR | merged | Make CI pass, support tokenizers 1.0, add tzdata on Windows |
| open-data-agent-platform/awesome-odap | [#15](https://github.com/open-data-agent-platform/awesome-odap/pull/15) | PR | merged | Add sqlite-graph-memory to Vector Memory and Retrieval |
| davepoon/buildwithclaude | [#1085](https://github.com/davepoon/buildwithclaude/pull/1085) | PR | merged | Add own-corpus-fix-check skill |
| EverMind-AI/EverOS | [#745](https://github.com/EverMind-AI/EverOS/pull/745) | PR | merged | fix(ingest): reject lone surrogate in message_ids with a 422 |
| QAInsights/awesome-ai-tools | [#830](https://github.com/QAInsights/awesome-ai-tools/issues/830) | issue | open | [Tool Submission] claude-memory-tidy |
| talhaanwarch/awesome-llmops-platforms | [#42](https://github.com/talhaanwarch/awesome-llmops-platforms/pull/42) | PR | open | Add tonydzi/verbatim-citation-gate to Guardrails |
| davila7/claude-code-templates | [#2045](https://github.com/davila7/claude-code-templates/pull/2045) | PR | merged | Add red-first-review plugin (external, pinned) |
| rhesis-ai/rhesis | [#3500](https://github.com/rhesis-ai/rhesis/issues/3500) | issue | closed | @observe on a sync generator ends the span before the stream runs: exceptions lost, status stays UNSET |
| anhermon/awesome-agent-observability | [#67](https://github.com/anhermon/awesome-agent-observability/pull/67) | PR | merged | Add agent-runtime-integrity-bench to Evaluation and testing |
| systempromptio/awesome-ai-agent-governance | [#250](https://github.com/systempromptio/awesome-ai-agent-governance/pull/250) | PR | merged | Add agent-approval-gate (tonydzi) to Policy Engines and Authorisation |
| eugeniughelbur/obsidian-second-brain | [#466](https://github.com/eugeniughelbur/obsidian-second-brain/pull/466) | PR | merged | Template: print a manual check command that runs as printed (#456 follow-up) |
| eugeniughelbur/obsidian-second-brain | [#465](https://github.com/eugeniughelbur/obsidian-second-brain/pull/465) | PR | merged | i18n: Russian trigger phrases for all 53 commands (#163) |
| rhesis-ai/rhesis | [#3499](https://github.com/rhesis-ai/rhesis/pull/3499) | PR | merged | fix(sdk): honour RHESIS_DISABLE_CONTENT_CAPTURE in @observe/@endpoint decorators |
| doobidoo/mcp-memory-service | [#2234](https://github.com/doobidoo/mcp-memory-service/pull/2234) | PR | merged | fix(storage): retrieve() raises StorageError when it cannot search (#1467) |
| Chat2AnyLLM/awesome-repo-configs | [#435](https://github.com/Chat2AnyLLM/awesome-repo-configs/pull/435) | PR | open | skill_repos.json: tonydzi/claude-skills -> tonydzi/github-growth |
| ai-job-search-dev/ai-job-search | [#935](https://github.com/ai-job-search-dev/ai-job-search/pull/935) | PR | closed | docs(readme): list html_report.py and report_data.py in the project tree |
| JSONbored/awesome-claude | [#6060](https://github.com/JSONbored/awesome-claude/pull/6060) | PR | closed | feat(content): add Lambda Cloud MCP server |
| tolkonepiu/best-of-mcp-servers | [#1060](https://github.com/tolkonepiu/best-of-mcp-servers/pull/1060) | PR | merged | Add project: lambda-cloud-mcp |
| mikwiseman/openramble | [#149](https://github.com/mikwiseman/openramble/issues/149) | issue | open | Independent noisy-room check of the bare engine: 85 clips, results and two questions |
| EverMind-AI/EverOS | [#704](https://github.com/EverMind-AI/EverOS/pull/704) | PR | merged | docs(windows): use real CLI commands in the WSL walkthrough |
| ai-for-developers/awesome-ai-coding-tools | [#1539](https://github.com/ai-for-developers/awesome-ai-coding-tools/pull/1539) | PR | open | Add whatsapp-mcp-kit to MCP Servers and Directories |
| github/awesome-copilot | [#6794](https://github.com/github/awesome-copilot/issues/6794) | issue | closed | [External Plugin]: commitment-ledger |
| silverstein/minutes | [#1442](https://github.com/silverstein/minutes/pull/1442) | PR | merged | docs: fix 4 broken relative links (apple-speech, dual-source capture plan) |
| sickn33/agentic-awesome-skills | [#2726](https://github.com/sickn33/agentic-awesome-skills/pull/2726) | PR | closed | feat: add finite-batch-job skill |
| browserbase/stagehand | [#3594](https://github.com/browserbase/stagehand/pull/3594) | PR | open | fix(extension): send code and keyCode for F1-F12 and Insert in keyPress |
| lancedb/lancedb | [#5319](https://github.com/lancedb/lancedb/pull/5319) | PR | closed | fix(python): keep the unit when converting np.timedelta64 to SQL |
| doobidoo/mcp-memory-service | [#2161](https://github.com/doobidoo/mcp-memory-service/pull/2161) | PR | merged | fix(handlers): import debug and time_parser from the real utils package (#1998) |
| oraios/serena | [#2305](https://github.com/oraios/serena/pull/2305) | PR | open | fix(hooks): read the hook payload from stdin as UTF-8 (#2303) |
| anima-research/agent-framework | [#1074](https://github.com/anima-research/agent-framework/pull/1074) | PR | open | fix(mcpl): an initialize error with no string message says the server gave none, with its code |
| science-of-finetuning/diffing-toolkit | [#89](https://github.com/science-of-finetuning/diffing-toolkit/pull/89) | PR | open | Align diff_mining chat SLR log-probs with the sliced input_ids |
| antra-tess/membrane | [#282](https://github.com/antra-tess/membrane/pull/282) | PR | open | fix(openrouter): skip a malformed tool_calls entry instead of failing the response |
| doobidoo/mcp-memory-service | [#2148](https://github.com/doobidoo/mcp-memory-service/pull/2148) | PR | merged | fix(sync): hybrid hub stops pulling back its own forwarded edits and deletes (#1506, part 2 of 2) |
| jyjyxt/awesome-agent-extensions | [#5](https://github.com/jyjyxt/awesome-agent-extensions/pull/5) | PR | merged | Add Claude Bible (rules-as-files plugin) |
| QwenLM/qwen-code | [#18477](https://github.com/QwenLM/qwen-code/pull/18477) | PR | open | fix(serve): treat an unreadable core count as no CPU signal in load admission |
| doobidoo/mcp-memory-service | [#2135](https://github.com/doobidoo/mcp-memory-service/pull/2135) | PR | merged | fix(sync): forward delta-sync events a hybrid hub applied to its secondary (#1506, part 1 of 2) |
| doobidoo/mcp-memory-service | [#2134](https://github.com/doobidoo/mcp-memory-service/pull/2134) | PR | closed | fix(sync): forward delta-sync events a hybrid hub applies to its secondary (#1506) |
| osaurus-ai/osaurus | [#3552](https://github.com/osaurus-ai/osaurus/pull/3552) | PR | merged | docs: fix stale undo-log references (FileOperationLog, ShellMutationLog) |
| thebigby10/awesome-obsidian | [#4](https://github.com/thebigby10/awesome-obsidian/pull/4) | PR | merged | Add SQLite Graph Memory |
| GetBindu/awesome-claude-code-and-skills | [#408](https://github.com/GetBindu/awesome-claude-code-and-skills/pull/408) | PR | closed | Core Development Skills: add tonydzi/claude-skills (github-growth) |
| Chat2AnyLLM/awesome-repo-configs | [#368](https://github.com/Chat2AnyLLM/awesome-repo-configs/pull/368) | PR | merged | Add tonydzi/claude-skills (github-growth plugin marketplace) |
| danyuchn/asd-ste100-skill | [#78](https://github.com/danyuchn/asd-ste100-skill/issues/78) | issue | closed | Data point: an STE rewrite of a 117 KB agent rulebook gave no measurable compliance gain in our test |
| modelscope/FunASR | [#3945](https://github.com/modelscope/FunASR/pull/3945) | PR | merged | fix(mcp): return JSON-RPC errors for malformed frames instead of exiting |
| pgvector/pgvector-python | [#176](https://github.com/pgvector/pgvector-python/issues/176) | issue | closed | Documentation proposal: Markdown agent-memory example using an existing Postgres DSN |
| junminhong/awesome-agent-skills | [#134](https://github.com/junminhong/awesome-agent-skills/pull/134) | PR | open | docs: add recall-notes |
| topoteretes/cognee-community | [#693](https://github.com/topoteretes/cognee-community/pull/693) | PR | open | feat(connector): add Obsidian vault data-source connector (cognee#4725) |
| getzep/graphiti | [#2165](https://github.com/getzep/graphiti/issues/2165) | issue | open | [Feature] remove_episode: undo the invalidations made by the removed episode |
| ai-boost/awesome-harness-engineering | [#442](https://github.com/ai-boost/awesome-harness-engineering/pull/442) | PR | closed | Add sqlite-graph-memory (Memory & State) |
| InftyAI/Awesome-LLMOps | [#715](https://github.com/InftyAI/Awesome-LLMOps/pull/715) | PR | merged | Add SQLite Graph Memory to RAG |
| tensorchord/Awesome-LLMOps | [#1219](https://github.com/tensorchord/Awesome-LLMOps/pull/1219) | PR | open | Add SQLite Graph Memory to Hybrid search |
| ARUNAGIRINATHAN-K/ai-agent-registry | [#559](https://github.com/ARUNAGIRINATHAN-K/ai-agent-registry/issues/559) | issue | open | Submit: sqlite-graph-memory |
| Airsequel/awesome-sqlite | [#19](https://github.com/Airsequel/awesome-sqlite/pull/19) | PR | open | Add sqlite-graph-memory to Tools |
| alantriesagain/awesome-local-first | [#57](https://github.com/alantriesagain/awesome-local-first/pull/57) | PR | merged | Add sqlite-graph-memory |
| OpenDataBox/awesome-agent-memory | [#20](https://github.com/OpenDataBox/awesome-agent-memory/pull/20) | PR | merged | Add SQLite Graph Memory to Frameworks, Products, and Resources |
| NipunaRanasinghe/awesome-ai-agents | [#278](https://github.com/NipunaRanasinghe/awesome-ai-agents/pull/278) | PR | merged | Add sqlite-graph-memory to EMERGING.md (Memory) |
| zhongkechen/awesome-local-first | [#39](https://github.com/zhongkechen/awesome-local-first/pull/39) | PR | closed | Add sqlite-graph-memory to Knowledge Management |
| Jenqyang/Awesome-AI-Agents | [#783](https://github.com/Jenqyang/Awesome-AI-Agents/pull/783) | PR | merged | Add sqlite-graph-memory to Tools |
| gavischneider/awesome-llm-wiki | [#25](https://github.com/gavischneider/awesome-llm-wiki/pull/25) | PR | merged | Add sqlite-graph-memory to MCP Servers and Integrations |
| MobinX/awesome-mcp-list | [#1341](https://github.com/MobinX/awesome-mcp-list/pull/1341) | PR | closed | Add tonydzi/sqlite-graph-memory to Knowledge & Memory |
| doobidoo/mcp-memory-service | [#2054](https://github.com/doobidoo/mcp-memory-service/pull/2054) | PR | merged | fix(cloudflare): set get_by_hash_is_store_scoped and close the write gaps first (#1915) |
| TencentCloud/TencentDB-Agent-Memory | [#1999](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1999) | PR | open | fix(l2): cap the agent read tool output to avoid context_length_exceeded |
| basicmachines-co/basic-memory | [#2125](https://github.com/basicmachines-co/basic-memory/issues/2125) | issue | closed | Adding the permalink re-serializes the whole frontmatter: indexing a flow-style vault rewrites every note |
| embeddings-benchmark/mteb | [#5898](https://github.com/embeddings-benchmark/mteb/pull/5898) | PR | merged | docs: fix baseline-random-encoder model name in adding_a_dataset |
| yzfly/awesome-context-engineering | [#137](https://github.com/yzfly/awesome-context-engineering/pull/137) | PR | closed | Add sqlite-graph-memory to Memory & Compression (EN + CN) |
| lancedb/vectordb-recipes | [#363](https://github.com/lancedb/vectordb-recipes/pull/363) | PR | open | Add agent memory over a markdown vault example |
| paperclipai/paperclip | [#21615](https://github.com/paperclipai/paperclip/pull/21615) | PR | closed | fix(cli): doctor repairs a missing tool action signing secret |
| mnemoverse/awesome-agent-memory | [#74](https://github.com/mnemoverse/awesome-agent-memory/issues/74) | issue | closed | Scope question: read-only Markdown/wikilink recall server for the memory MCP comparison page |
| eugeniughelbur/obsidian-second-brain | [#401](https://github.com/eugeniughelbur/obsidian-second-brain/pull/401) | PR | merged | retrieval_eval: count fused, skipped and fallback queries in default mode (#386) |
| configure-dev/configure-quickstart | [#6](https://github.com/configure-dev/configure-quickstart/issues/6) | issue | open | message-agent declares Node >=18 while configure-spectrum requires >=20 |
| langchain-ai/docs | [#7574](https://github.com/langchain-ai/docs/issues/7574) | issue | closed | [integration]: SQLiteGraphMemoryRetriever (langchain-sqlite-graph-memory) |
| thinking-machines-lab/tinker-cookbook | [#997](https://github.com/thinking-machines-lab/tinker-cookbook/pull/997) | PR | open | fix(eval): bind MCQ extraction to the last answer, and grade LongBench with it |
| doobidoo/mcp-memory-service | [#1924](https://github.com/doobidoo/mcp-memory-service/pull/1924) | PR | merged | fix(hybrid): carry store through the sync queue to the secondary (#1915) |
| aaronsb/obsidian-mcp-plugin | [#371](https://github.com/aaronsb/obsidian-mcp-plugin/pull/371) | PR | merged | chore(lint): lint tests/ with a test-scoped rule set (#353) |
| MemTensor/MemOS | [#2566](https://github.com/MemTensor/MemOS/pull/2566) | PR | open | fix(plugin): keep trial counters recorded while a skill rebuild awaits the LLM |
| zhayujie/CowAgent | [#3917](https://github.com/zhayujie/CowAgent/pull/3917) | PR | merged | docs: remove nonexistent -r alias for cow skill list --remote |
| doobidoo/mcp-memory-service | [#1923](https://github.com/doobidoo/mcp-memory-service/pull/1923) | PR | merged | fix(cloudflare): honor store on read paths (part of #1915) |
| BasedHardware/omi | [#24926](https://github.com/BasedHardware/omi/issues/24926) | issue | closed | macOS desktop: always-on recording stops on willSleep and never resumes while the Mac sits in DarkWake (no didWake until HID activity) |
| caura-ai/caura | [#2364](https://github.com/caura-ai/caura/pull/2364) | PR | open | docs(common): document LOCAL_EMBEDDING_MODEL, UVICORN_ACCESS_LOG and SLOW_QUERY_THRESHOLD_MS in .env.example |
| StudentSuite/awesome-skills-plugins-for-students | [#343](https://github.com/StudentSuite/awesome-skills-plugins-for-students/pull/343) | PR | closed | Add tonydzi/second-brain-starter-kit (Plugins, Note-Taking) |
| doobidoo/mcp-memory-service | [#1913](https://github.com/doobidoo/mcp-memory-service/pull/1913) | PR | merged | fix(cloudflare): keep a store per memory, confine hash-addressed ops (#1878) |
| mansucache/awesome-markdown | [#43](https://github.com/mansucache/awesome-markdown/issues/43) | issue | closed | Recommend: sqlite-graph-memory (search a Markdown notes folder by vector + wikilinks, for AI agents) |
| mahmoudsajjadi/awesome-ai-coding-tools | [#24](https://github.com/mahmoudsajjadi/awesome-ai-coding-tools/pull/24) | PR | merged | Add sqlite-graph-memory to MCP Servers for Coding |
| basicmachines-co/basic-memory | [#2067](https://github.com/basicmachines-co/basic-memory/pull/2067) | PR | closed | fix(mcp): a failed similar-note probe never fails bm_write |
| aaronsb/obsidian-mcp-plugin | [#367](https://github.com/aaronsb/obsidian-mcp-plugin/pull/367) | PR | merged | fix(view): clear the view.active timeout once the lookup settles |
| doobidoo/mcp-memory-service | [#1887](https://github.com/doobidoo/mcp-memory-service/pull/1887) | PR | merged | fix(consolidation): default MCP_TYPED_EDGES_ENABLED to false |
| vmfunc/sif | [#427](https://github.com/vmfunc/sif/pull/427) | PR | merged | test(httpx): keep BenchmarkConnReuse's no-drain control valid on go 1.27 |
| BasedHardware/omi | [#24765](https://github.com/BasedHardware/omi/issues/24765) | issue | closed | macOS desktop: Screen analysis turns itself back on after being disabled (settings sync overrides the toggle) |
| DEEP-JLU/Awesome-Graph-Engineering | [#13](https://github.com/DEEP-JLU/Awesome-Graph-Engineering/pull/13) | PR | merged | Add sqlite-graph-memory to Open-Source Libraries (Individual Intelligence) |
| scadastrangelove/awesome-ai-security-tools | [#223](https://github.com/scadastrangelove/awesome-ai-security-tools/pull/223) | PR | merged | Watchlist: add agent-leash |
| hanishrao/collective-ai-tools | [#520](https://github.com/hanishrao/collective-ai-tools/pull/520) | PR | merged | feat: Add sqlite-graph-memory to Developer Tools |
| Sami-Uysal/awesome-open-ai-developer-tools | [#80](https://github.com/Sami-Uysal/awesome-open-ai-developer-tools/pull/80) | PR | merged | Add sqlite-graph-memory to Model Context Protocol (MCP) |
| zilliztech/memsearch | [#836](https://github.com/zilliztech/memsearch/pull/836) | PR | open | fix(codex): use a ChatGPT-accepted default summarize model and mark failed summaries |
| basicmachines-co/basic-memory | [#2049](https://github.com/basicmachines-co/basic-memory/pull/2049) | PR | closed | fix(integrations): cancel the Hermes MCP actor once so a repeat shutdown cannot orphan bm mcp |
| yzfly/Awesome-MCP-ZH | [#944](https://github.com/yzfly/Awesome-MCP-ZH/pull/944) | PR | merged | 新增 sqlite-graph-memory 到 🧠 知识、记忆与 RAG |
| kyrolabs/awesome-agents | [#935](https://github.com/kyrolabs/awesome-agents/pull/935) | PR | closed | Add sqlite-graph-memory to Memory - Knowledge Management |
| tonyzedginidze/awesome-opensource-ai | [#917](https://github.com/tonyzedginidze/awesome-opensource-ai/pull/917) | PR | merged | Add sqlite-graph-memory to Agent Memory & State |
| extractumio/terminum | [#8](https://github.com/extractumio/terminum/issues/8) | issue | closed | macOS host: files never enable, helper install aborts on zsh 'no matches found: terminusd-agent-*' |
| antra-tess/hermes-autobio | [#1](https://github.com/antra-tess/hermes-autobio/pull/1) | PR | open | fix(search): memory_search no longer returns nothing for question-shaped queries |
| eugeniughelbur/obsidian-second-brain | [#381](https://github.com/eugeniughelbur/obsidian-second-brain/pull/381) | PR | merged | Fix Hermes hook install steps that left the hook silently off |
| gourabanandad/error-translator-cli-v2 | [#122](https://github.com/gourabanandad/error-translator-cli-v2/pull/122) | PR | merged | test: pin the auto hook's KeyboardInterrupt output end to end |
| karanb192/awesome-claude-skills | [#629](https://github.com/karanb192/awesome-claude-skills/pull/629) | PR | open | Add Second Brain Starter Kit to Skill Collections |
| undefined-ui/second-brain-os | [#9](https://github.com/undefined-ui/second-brain-os/issues/9) | issue | open | track-jev: call shapes in getting-started and build-swap-in-jev do not match typesafe_sdk 0.7.5 |
| ParadevAI/Paradev | [#9002](https://github.com/ParadevAI/Paradev/pull/9002) | PR | open | fix(agent-setup): stop Grok hook errors outside Paradev terminals |
| screenpipe/screenpipe | [#7801](https://github.com/screenpipe/screenpipe/issues/7801) | issue | closed | Startup fails with PoolTimedOut after ~5 s when DB is locked: read-pool acquire_timeout (5 s) equals busy_timeout (5 s), masking typed SQLITE_BUSY |
| Sagargupta16/awesome-mcp-servers | [#227](https://github.com/Sagargupta16/awesome-mcp-servers/pull/227) | PR | merged | Add SQLite Graph Memory to Knowledge Management |
| punkpeye/awesome-mcp-servers | [#17872](https://github.com/punkpeye/awesome-mcp-servers/pull/17872) | PR | open | Add tonydzi/sqlite-graph-memory to Knowledge & Memory 🤖🤖🤖 |
| eugeniughelbur/obsidian-second-brain | [#377](https://github.com/eugeniughelbur/obsidian-second-brain/pull/377) | PR | merged | health: flag a source that calls itself unverified but has no source_quality (#258) |
| SiderealPress/Lobster | [#2317](https://github.com/SiderealPress/Lobster/pull/2317) | PR | open | fix(update-check): only notify when local is actually behind origin/main |
| SeeRay11/OpenFlow | [#27](https://github.com/SeeRay11/OpenFlow/pull/27) | PR | open | fix(flow): free only the exact port on Windows, not every port it prefixes |
| katana108/swarm-question-battery | [#1](https://github.com/katana108/swarm-question-battery/pull/1) | PR | open | Ignore CRLF line endings in the battery freeze check |
| stancsz/second-brain | [#27](https://github.com/stancsz/second-brain/issues/27) | issue | closed | search(): natural-language queries are FTS5 syntax errors (README example 'Why SQLite?' crashes) |
| eugeniughelbur/obsidian-second-brain | [#369](https://github.com/eugeniughelbur/obsidian-second-brain/pull/369) | PR | merged | save_note: return an error when a target parent is a file |
| eugeniughelbur/obsidian-second-brain | [#368](https://github.com/eugeniughelbur/obsidian-second-brain/pull/368) | PR | merged | move_note: return an error when a destination parent is a file |
| hashgraph-online/awesome-ai-plugins | [#1006](https://github.com/hashgraph-online/awesome-ai-plugins/pull/1006) | PR | merged | Add second-brain-starter-kit to Development & Workflow |
| lichuang/awesome-sqlite | [#9](https://github.com/lichuang/awesome-sqlite/pull/9) | PR | closed | Add tonydzi/sqlite-graph-memory to other |
| coddy-project/coddy-agent | [#626](https://github.com/coddy-project/coddy-agent/pull/626) | PR | merged | fix(fs): write, edit, apply_patch and mv replace a file atomically |
| kalanakt/awesome-telegram | [#141](https://github.com/kalanakt/awesome-telegram/pull/141) | PR | merged | Add telegram-mcp-kit to Open Source Tools |
| dalisoft/awesome-ai-coding | [#127](https://github.com/dalisoft/awesome-ai-coding/pull/127) | PR | merged | Add second-brain-starter-kit to Tools |
| ebertti/awesome-telegram | [#394](https://github.com/ebertti/awesome-telegram/pull/394) | PR | merged | Add telegram-mcp-kit to Tools |
| screenpipe/screenpipe | [#7770](https://github.com/screenpipe/screenpipe/issues/7770) | issue | closed | bug(retention): media mode never evicts silent audio chunks, rarely evicts compacted video chunks (total_deleted stays 0) |
| CryogenicPlanet/chirp | [#83](https://github.com/CryogenicPlanet/chirp/issues/83) | issue | closed | Fresh local board never becomes ready on Linux x64 (WSL2): probe fails with a SchemaError on seq, and boot records empty stderr |
| heyanuja/text-to-speech-free | [#1](https://github.com/heyanuja/text-to-speech-free/pull/1) | PR | open | fix silent play after pause+stop and after clicking a word while paused |
| iwsfutcmd/unicodedataplus | [#5](https://github.com/iwsfutcmd/unicodedataplus/pull/5) | PR | closed | Skip PyPy 3.9 wheels so the 17.0.0 build can publish |
| jacobajit/onuw-eval | [#1](https://github.com/jacobajit/onuw-eval/pull/1) | PR | open | Tanner death blocks a Werewolf win |
| krisciu/emergence-playtest | [#1](https://github.com/krisciu/emergence-playtest/pull/1) | PR | open | Update root SHA256SUMS.txt to the feedback-002 build |
| LydNot/occident-institute | [#1](https://github.com/LydNot/occident-institute/pull/1) | PR | open | porkbun_dns: stop --mail from recreating TXT records on every run |
| gwern/gwern.net | [#61](https://github.com/gwern/gwern.net/pull/61) | PR | merged | Bash: fix all ShellCheck error-severity findings (part of #44) |
| cqzou/genagent | [#2](https://github.com/cqzou/genagent/pull/2) | PR | open | Fix import without OPENAI_API_KEY and parse_json on escaped quotes |
| Dunya-8a/right-of-way | [#1](https://github.com/Dunya-8a/right-of-way/pull/1) | PR | open | fix(close-call): build puzzles for six-digit NORAD objects; skip docked pairs |
| codeinred/recursive-variant | [#6](https://github.com/codeinred/recursive-variant/pull/6) | PR | open | Fix MSVC build with std::pair / std::map recursive references (#3) |
| meaningalignment/institutions | [#19](https://github.com/meaningalignment/institutions/pull/19) | PR | merged | Sync package-lock.json with package.json so npm ci works |
| sipec/multipost | [#5](https://github.com/sipec/multipost/pull/5) | PR | open | Add README with local setup steps |
| safety-research/impossiblebench | [#8](https://github.com/safety-research/impossiblebench/pull/8) | PR | open | Fix _iv prompt id not detected at the end of SWE-bench task names |
| vmfunc/sif | [#417](https://github.com/vmfunc/sif/pull/417) | PR | merged | fix(httpx): keep the no-drain reuse control valid on go 1.27 |
| morphenius/claude-skills | [#1](https://github.com/morphenius/claude-skills/pull/1) | PR | open | fix(duet): drop leftover resume and session-economy probe guidance (v2.1.2) |
| louislva/sol | [#3](https://github.com/louislva/sol/pull/3) | PR | open | Extract the Reid 2019 source with a relative tar path |
| mrmoxon/mrmoxon.github.io | [#6](https://github.com/mrmoxon/mrmoxon.github.io/pull/6) | PR | open | Fix five broken links in four essays |
| deepfates/imp | [#381](https://github.com/deepfates/imp/pull/381) | PR | closed | Tests: the consumer-death stream test waits for a pool place, not 100 ms |
| LuxiaSL/anamnesis | [#47](https://github.com/LuxiaSL/anamnesis/pull/47) | PR | merged | Pin LF line endings so a Windows checkout keeps the pinned bytes |
| HCAI-Lab-GT/capabilibara | [#10](https://github.com/HCAI-Lab-GT/capabilibara/pull/10) | PR | open | Make the fresh-clone quick start and test command work |
| tim0120/SleepSwitch | [#1](https://github.com/tim0120/SleepSwitch/pull/1) | PR | open | Explain why sleep-switch toggle refuses an unknown status |
| sksq96/jevgram | [#1](https://github.com/sksq96/jevgram/pull/1) | PR | open | check: spend the instance's daily budget only on admitted checks |
| viemccoy/excalibur | [#3](https://github.com/viemccoy/excalibur/issues/3) | issue | open | archive_artifact manifest is named archive-artifact (chargebook and 63 other casts use snake_case) |
| felixbinder/introspection_self_prediction | [#130](https://github.com/felixbinder/introspection_self_prediction/pull/130) | PR | open | Fix meta-level data file repeating rows for single-sample models (#124) |
| hazelgrove/hazel | [#2722](https://github.com/hazelgrove/hazel/pull/2722) | PR | closed | A refractor trigger keeps its target grouped (^^probe(1 + 2) * 3) |
| science-of-finetuning/diffing-toolkit | [#88](https://github.com/science-of-finetuning/diffing-toolkit/pull/88) | PR | merged | Cover ADL on chat datasets and fix the chat path it exposed |
| anima-research/agent-framework | [#760](https://github.com/anima-research/agent-framework/pull/760) | PR | merged | fix(tool-presentation): read a presentation or defaults file saved with a UTF-8 BOM (#758) |
| PicadoLabs/build-with-ai | [#166](https://github.com/PicadoLabs/build-with-ai/pull/166) | PR | merged | fix(ui): strip carriage returns from git status porcelain paths |
| headroomlabs-ai/headroom | [#4435](https://github.com/headroomlabs-ai/headroom/pull/4435) | PR | merged | docs: fix generate_report example arguments |
| koji/awesome-llm-agents | [#55](https://github.com/koji/awesome-llm-agents/pull/55) | PR | open | Add tonydzi/second-brain-starter-kit to Skills |
| michielhdoteth/awesome-ai-agent-tools | [#133](https://github.com/michielhdoteth/awesome-ai-agent-tools/pull/133) | PR | merged | Add Second Brain Starter Kit to Claude Code plugins catalog |
| AIAnytime/Awesome-MCP-Servers | [#275](https://github.com/AIAnytime/Awesome-MCP-Servers/pull/275) | PR | merged | Add sqlite-graph-memory |
| toolsdk-ai/toolsdk-mcp-registry | [#944](https://github.com/toolsdk-ai/toolsdk-mcp-registry/pull/944) | PR | merged | Add sqlite-graph-memory MCP server |
| Chat2AnyLLM/awesome-repo-configs | [#261](https://github.com/Chat2AnyLLM/awesome-repo-configs/pull/261) | PR | merged | Add tonydzi/sqlite-graph-memory to mcp_server_repos.json |
| TensorBlock/awesome-mcp-servers | [#4210](https://github.com/TensorBlock/awesome-mcp-servers/pull/4210) | PR | merged | Add tonydzi/sqlite-graph-memory to Knowledge Management & Memory |
| mcpHQ/awesome-mcp-servers | [#349](https://github.com/mcpHQ/awesome-mcp-servers/pull/349) | PR | merged | Add sqlite-graph-memory (AI, Agents, and Memory) |
| QwenLM/qwen-code | [#14855](https://github.com/QwenLM/qwen-code/pull/14855) | PR | merged | test(core): characterize leader delivery and terminal state per host class |
| antra-tess/membrane | [#171](https://github.com/antra-tess/membrane/pull/171) | PR | merged | fix(xml-tools): mark a parameter nullable only when its enum admits null (#150) |
| eugeniughelbur/obsidian-second-brain | [#343](https://github.com/eugeniughelbur/obsidian-second-brain/pull/343) | PR | merged | Fix move_note swapping note contents under cloud sync (#324) |
| antra-tess/terminal-sessions-mcp | [#25](https://github.com/antra-tess/terminal-sessions-mcp/pull/25) | PR | merged | fix(stdio): exit on SIGINT, SIGTERM and closed stdin regardless of session state (#17) |
| undefined-ui/second-brain-os | [#7](https://github.com/undefined-ui/second-brain-os/pull/7) | PR | open | Example: a worked ingest |
| tabudz/vul4py | [#1](https://github.com/tabudz/vul4py/issues/1) | issue | open | scan reports 1/10 OK on a 2025 subset: install_cmds omits test extras, and deps are unpinned |
| hashgraph-online/awesome-ai-plugins | [#881](https://github.com/hashgraph-online/awesome-ai-plugins/pull/881) | PR | merged | Add sqlite-graph-memory to Development & Workflow |
| undefined-ui/second-brain-os | [#6](https://github.com/undefined-ui/second-brain-os/pull/6) | PR | open | Fix the Jev Wikipedia link and add verified URLs to resources/repos.md |
| desplega-ai/agent-swarm | [#2278](https://github.com/desplega-ai/agent-swarm/pull/2278) | PR | merged | docs: point env reference links to the published page (docs/ENVS.md was moved) |
| mnemoverse/awesome-agent-memory | [#35](https://github.com/mnemoverse/awesome-agent-memory/pull/35) | PR | merged | Add sqlite-graph-memory to MCP memory servers |
| tfatykhov/awesome-agent-memory | [#28](https://github.com/tfatykhov/awesome-agent-memory/pull/28) | PR | merged | Add sqlite-graph-memory to Local-First & Coding-Agent Memory |
| chatmcp/mcpso | [#5734](https://github.com/chatmcp/mcpso/issues/5734) | issue | closed | Submit MCP Server: sqlite-graph-memory (io.github.tonydzi/sqlite-graph-memory) |
| neoneye/agent-memory-atlas | [#30](https://github.com/neoneye/agent-memory-atlas/issues/30) | issue | closed | Propose sqlite-graph-memory: Graph RAG on SQLite with a CI-recomputed memory-bench |
| screenpipe/screenpipe | [#7700](https://github.com/screenpipe/screenpipe/issues/7700) | issue | closed | Verify Windows audio handle growth on physical hardware after #7939 |
| lukalotl/polyp.observer | [#2](https://github.com/lukalotl/polyp.observer/pull/2) | PR | open | Import the component files explicitly so case-insensitive filesystems resolve them |
| lukalotl/polyp.observer | [#1](https://github.com/lukalotl/polyp.observer/issues/1) | issue | open | Build and run creator break on case-insensitive filesystems (ScoreExamples.tsx vs scoreExamples.ts) |
| anima-research/connectome-host | [#283](https://github.com/anima-research/connectome-host/pull/283) | PR | merged | fix(webui): a subagent's alert rows clear once it leaves the health snapshot |
| science-of-finetuning/diffing-toolkit | [#87](https://github.com/science-of-finetuning/diffing-toolkit/pull/87) | PR | merged | Fix missing layer norms after re-running ADL on a new layer, and raise a clear error |
| ComposioHQ/composio | [#4938](https://github.com/ComposioHQ/composio/pull/4938) | PR | open | fix(py): reject async trigger callbacks at registration |
| anima-research/agent-framework | [#402](https://github.com/anima-research/agent-framework/pull/402) | PR | merged | fix(gate): load gate.json and privileged-users files saved with a UTF-8 BOM (#395) |
| langroid/langroid | [#1262](https://github.com/langroid/langroid/pull/1262) | PR | closed | docs: fix three broken tutorial snippets (LM Studio URL, SQLChatAgent, unterminated string) |
| caura-ai/caura | [#2088](https://github.com/caura-ai/caura/pull/2088) | PR | merged | docs: fix stale caura_manage op list and moved document_repository path |
| NVIDIA-NeMo/Speech | [#16385](https://github.com/NVIDIA-NeMo/Speech/pull/16385) | PR | open | Fix corpus cpWER aggregation across sessions |
| SeemSeam/claude_codex_bridge | [#393](https://github.com/SeemSeam/claude_codex_bridge/issues/393) | issue | closed | mobile_gateway: paired device token is not bound to its project (cross-project upload/message) |
| onetrust-oss/ai-guard-sdk | [#5](https://github.com/onetrust-oss/ai-guard-sdk/issues/5) | issue | open | redact(): out-of-range REDACT match is skipped silently but reported as applied (fails open) |
| Vigil-SOC/vigil | [#2272](https://github.com/Vigil-SOC/vigil/pull/2272) | PR | merged | Expire an LLM job when its caller stops waiting |
| mariagorskikh/open-instinct | [#36](https://github.com/mariagorskikh/open-instinct/pull/36) | PR | merged | fix(scripts): run workspace checks on Windows |
| mariagorskikh/open-instinct | [#35](https://github.com/mariagorskikh/open-instinct/pull/35) | PR | merged | fix(inkbox): persist durable inbox on Windows |
| mariagorskikh/open-instinct | [#34](https://github.com/mariagorskikh/open-instinct/pull/34) | PR | merged | fix(policy): match escaped blocked merchant names |
| zilliztech/memsearch | [#796](https://github.com/zilliztech/memsearch/pull/796) | PR | merged | fix(compact): time-stamp the Memory Compact heading (#768) |
| mariagorskikh/open-instinct | [#16](https://github.com/mariagorskikh/open-instinct/pull/16) | PR | merged | deploy: copy the context manifest into the gateway image so it builds |
| aiunderwriting/AIUC-1-Changelog | [#2](https://github.com/aiunderwriting/AIUC-1-Changelog/issues/2) | issue | open | A008: cover secrets returned by the agent runtime's own APIs, and require per-path redaction tests (real incident, google/adk-python, fixed 2026-10-03) |
| coreweave/forge-agent-lens-for-claude-code | [#194](https://github.com/coreweave/forge-agent-lens-for-claude-code/issues/194) | issue | open | Native Windows: daemon cannot bind its socket, and the hook ignores daemon_socket |
| zilliztech/memsearch | [#790](https://github.com/zilliztech/memsearch/pull/790) | PR | open | fix: let compact write into a store directory not named memory |
| headroomlabs-ai/headroom | [#4051](https://github.com/headroomlabs-ai/headroom/pull/4051) | PR | merged | docs(security): sync runtime-env knob table with RUNTIME_ENV_KNOBS |
| NVIDIA/SkillSpector | [#807](https://github.com/NVIDIA/SkillSpector/pull/807) | PR | merged | docs(dev): fix llm_analyzer_base source links |
| mariagorskikh/open-instinct | [#12](https://github.com/mariagorskikh/open-instinct/pull/12) | PR | merged | fix(policy): blocked merchants are missed unless the name is a top-level key |
| mariagorskikh/open-instinct | [#11](https://github.com/mariagorskikh/open-instinct/pull/11) | PR | merged | ci: build before typecheck so the check job can pass |
| QwenLM/qwen-code | [#13616](https://github.com/QwenLM/qwen-code/pull/13616) | PR | merged | test(desktop): pin both Linux release legs to the ubuntu-22.04 glibc floor |
| DasterProkio/awesome-ai-companion | [#43](https://github.com/DasterProkio/awesome-ai-companion/pull/43) | PR | closed | Add The Bible Framework (persona as versioned rules) to Memory & Identity |
| OWASP/www-project-agentic-skills-top-10 | [#89](https://github.com/OWASP/www-project-agentic-skills-top-10/pull/89) | PR | open | proposals/ast-fixture-corpus: AST09 actor-tamper vector (requested in #81) + two JCS canonicalization vectors |
| langroid/langroid | [#1191](https://github.com/langroid/langroid/pull/1191) | PR | closed | docs: task-termination guide passes single_round/done_if_response to TaskConfig, where they are silently ignored |
| ctxrs/ctx | [#1117](https://github.com/ctxrs/ctx/pull/1117) | PR | merged | docs: fix broken link to the v0.4.0 Sift benchmark in README |
| pydantic/pydantic-ai | [#9835](https://github.com/pydantic/pydantic-ai/pull/9835) | PR | closed | fix(bedrock): keep every `nova_code_interpreter_result` toolResult content block |
| QwenLM/qwen-code | [#13312](https://github.com/QwenLM/qwen-code/pull/13312) | PR | merged | fix(mcp): name the capped server timeout in App read timeout warnings |
| screenpipe/screenpipe | [#7401](https://github.com/screenpipe/screenpipe/issues/7401) | issue | closed | Windows: communications-output loopback (USB speakerphone) dies 200ms after start with 'disconnected', while /health keeps reporting the device active — call far-end silently lost |
| pydantic/pydantic-ai | [#9444](https://github.com/pydantic/pydantic-ai/issues/9444) | issue | closed | A provider response with no usage object is recorded as zero tokens, not as unknown |
| tenequm/pond | [#321](https://github.com/tenequm/pond/pull/321) | PR | merged | fix(schedule): report a systemd timer with no next elapse as broken |
| basicmachines-co/basic-memory | [#1617](https://github.com/basicmachines-co/basic-memory/pull/1617) | PR | closed | fix(mcp): report the real checksum from write_note and edit_note (#1586) |
| ChromeDevTools/chrome-devtools-mcp | [#2852](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/2852) | PR | merged | docs: correct CLI availability of extension tools |
| headroomlabs-ai/headroom | [#3832](https://github.com/headroomlabs-ai/headroom/pull/3832) | PR | merged | docs: mark HeadroomClient provider as required, not auto-detected |
| QwenLM/qwen-code | [#12875](https://github.com/QwenLM/qwen-code/pull/12875) | PR | closed | fix(core): add opt-in failMode: "closed" for PreToolUse command hooks |
| bytedance/deer-flow | [#5843](https://github.com/bytedance/deer-flow/pull/5843) | PR | merged | fix(docs): harness docs document an async client API that does not exist |
| deepset-ai/haystack | [#12889](https://github.com/deepset-ai/haystack/pull/12889) | PR | closed | fix: merge generation_kwargs tools with the component's own tools in OpenAIChatGenerator |
| anthropics/claude-code | [#95920](https://github.com/anthropics/claude-code/issues/95920) | issue | closed | Scheduled tasks: nextFire returns a fabricated "now + 365 days" when no match falls inside its 366-day scan window |
| langroid/langroid | [#1148](https://github.com/langroid/langroid/pull/1148) | PR | merged | docs: fix dead github-cli link in CONTRIBUTING |
| browser-use/browser-use | [#5867](https://github.com/browser-use/browser-use/pull/5867) | PR | closed | docs(actor): fix drag_to parameter name in Element API reference |
| teng-lin/notebooklm-py | [#2432](https://github.com/teng-lin/notebooklm-py/issues/2432) | issue | closed | wait_for_completion returns REMOVED for generations that completed — absence of task_id from the studio list is inferred, never verified (0.8.2) |
| QwenLM/qwen-code | [#12422](https://github.com/QwenLM/qwen-code/pull/12422) | PR | closed | fix(acp): report max_tokens instead of end_turn on unresolved output truncation |
| LambdaLabsML/the_lab.api | [#7](https://github.com/LambdaLabsML/the_lab.api/issues/7) | issue | open | optimization/test_project: baseline fails its own accuracy gate on 3 of 7 kernels |
| LambdaLabsML/the_lab.api | [#6](https://github.com/LambdaLabsML/the_lab.api/pull/6) | PR | closed | fix(dashboard): install node dependencies before building |
| LambdaLabsML/the_lab.api | [#5](https://github.com/LambdaLabsML/the_lab.api/pull/5) | PR | closed | fix(mcp): resolve the API port from runtime.json instead of assuming 8000 |
| BerriAI/litellm | [#42172](https://github.com/BerriAI/litellm/issues/42172) | issue | open | [Bug]: anthropic/<model> with a third-party api_base receives the client's Claude subscription OAuth token instead of the deployment's configured api_key (with forward_llm_provider_auth_headers either on or off) |
| pydantic/pydantic-ai | [#8551](https://github.com/pydantic/pydantic-ai/issues/8551) | issue | closed | An uninstrumented delegate's usage is credited to the caller's agent run span |
| chigwell/telegram-mcp | [#227](https://github.com/chigwell/telegram-mcp/pull/227) | PR | merged | feat: make per-tool extension allowlists configurable via TELEGRAM_FILE_EXTENSIONS (closes #226) |
| mem0ai/mem0 | [#7361](https://github.com/mem0ai/mem0/pull/7361) | PR | open | docs(llms): Sarvam sampling params go inside the model dict |
| pydantic/pydantic-ai | [#8451](https://github.com/pydantic/pydantic-ai/issues/8451) | issue | closed | Concurrent delegate runs still over-report usage on their agent-run spans after #8417 |
| basicmachines-co/basic-memory | [#1578](https://github.com/basicmachines-co/basic-memory/issues/1578) | issue | closed | Harden HTTP/SSE transport: `basic-memory mcp` defaults to 0.0.0.0 with no auth (contradicts SECURITY.md) |
| oraios/serena | [#2048](https://github.com/oraios/serena/pull/2048) | PR | closed | docs(clients): fix CC system prompt override command (prompts print-cc-system-prompt-override) |
| DeusData/codebase-memory-mcp | [#2225](https://github.com/DeusData/codebase-memory-mcp/pull/2225) | PR | merged | docs: MCP tool count is 17; document get_file_outline, compare_graphs, check_index_coverage |
| LambdaLabsML/the_lab.api | [#4](https://github.com/LambdaLabsML/the_lab.api/pull/4) | PR | closed | fix(mcp): keep the bridge importable under the system python3 (3.9) |
| cristicretu/diri | [#305](https://github.com/cristicretu/diri/pull/305) | PR | merged | engine: sanitize bracketed text in Session::paste_text (#275) |
| NangoHQ/nango | [#7544](https://github.com/NangoHQ/nango/pull/7544) | PR | closed | feat(integrations): add support for huggingface |
| NangoHQ/nango | [#7543](https://github.com/NangoHQ/nango/pull/7543) | PR | closed | feat(integrations): add support for cohere |
| NangoHQ/nango | [#7542](https://github.com/NangoHQ/nango/pull/7542) | PR | closed | feat(integrations): add support for fireworks-ai |
| NangoHQ/nango | [#7541](https://github.com/NangoHQ/nango/pull/7541) | PR | closed | feat(integrations): add support for together-ai |
| NangoHQ/nango | [#7540](https://github.com/NangoHQ/nango/pull/7540) | PR | closed | feat(integrations): add support for groq |
| NangoHQ/nango | [#7539](https://github.com/NangoHQ/nango/pull/7539) | PR | closed | feat(integrations): add support for deepseek |
| NangoHQ/nango | [#7537](https://github.com/NangoHQ/nango/pull/7537) | PR | closed | feat(integrations): add support for mistral |
| Kong/kong | [#14999](https://github.com/Kong/kong/pull/14999) | PR | open | fix(ai-proxy): keep empty anthropic tools array |
| NangoHQ/nango | [#7533](https://github.com/NangoHQ/nango/pull/7533) | PR | closed | feat(integrations): add support for lambda-cloud |
| NangoHQ/nango | [#7532](https://github.com/NangoHQ/nango/pull/7532) | PR | closed | feat(integrations): add support for openrouter |
| nanbingxyz/5ire | [#437](https://github.com/nanbingxyz/5ire/issues/437) | issue | open | Hardening: main BrowserWindow uses webSecurity:false + nodeIntegration:true (Electron security defaults) |
| openai/openai-agents-python | [#5026](https://github.com/openai/openai-agents-python/issues/5026) | issue | closed | Skills frontmatter parser mangles multi-line descriptions (folded >, literal \|, wrapped lines) in the skill index |
| basicmachines-co/basic-memory | [#1551](https://github.com/basicmachines-co/basic-memory/pull/1551) | PR | closed | feat(core): accept SQLite URLs in database_url (#539) |
| microsoft/playwright | [#42669](https://github.com/microsoft/playwright/issues/42669) | issue | closed | [BiDi] firefox channel="moz-firefox": driver crashes on console log of object with non-primitive toString/valueOf ("Cannot convert object to primitive value") |
| gklein/fullsend-autopilot | [#1](https://github.com/gklein/fullsend-autopilot/issues/1) | issue | open | unattended merges: how do you reconstruct what the agent did + roll back? |
| mixelpixx/Konnect | [#505](https://github.com/mixelpixx/Konnect/pull/505) | PR | merged | fix(platform): discover KiCad's socket from metadata, never by connecting |
| elgorro/aiquila | [#504](https://github.com/elgorro/aiquila/pull/504) | PR | merged | fix(mcp): treat Talk's 304 Not Modified as an empty result |
| google/adk-go | [#1543](https://github.com/google/adk-go/pull/1543) | PR | merged | feat(model/openaimodel): support image/file input via genai InlineData/FileData parts |
| osaurus-ai/osaurus | [#2669](https://github.com/osaurus-ai/osaurus/pull/2669) | PR | merged | docs: fix six relative links that resolve to files that do not exist |
| areal-project/AReaL | [#1685](https://github.com/areal-project/AReaL/pull/1685) | PR | merged | docs: repoint doc links left behind by the bilingual docs split |
| zilliztech/memsearch | [#725](https://github.com/zilliztech/memsearch/pull/725) | PR | closed | feat(plugins): make the daily memory filename collision-safe on synced directories |
| llvm/llvm-project | [#221677](https://github.com/llvm/llvm-project/pull/221677) | PR | closed | [Github] Make code-format-helper --extensions ordering deterministic |
| vansh7nvc/Abstractify | [#69](https://github.com/vansh7nvc/Abstractify/pull/69) | PR | merged | feat(export): add RIS citation exporter for Zotero and Mendeley (#10) |
| mixelpixx/Konnect | [#442](https://github.com/mixelpixx/Konnect/pull/442) | PR | merged | fix(platform): record each server and sweep dead records at startup |
| mixelpixx/Konnect | [#439](https://github.com/mixelpixx/Konnect/pull/439) | PR | closed | fix(drc): name what owns each DRC report item (#413) |
| mongodb-js/mongodb-mcp-server | [#1491](https://github.com/mongodb-js/mongodb-mcp-server/pull/1491) | PR | closed | docs: fix Azure deploy paths after the v3 multi-package move |
| darrenhinde/OpenAgentsControl | [#356](https://github.com/darrenhinde/OpenAgentsControl/pull/356) | PR | closed | docs: point plugin setup links at the sections that replaced the removed guides |
| microsoft/semantic-kernel | [#14371](https://github.com/microsoft/semantic-kernel/pull/14371) | PR | merged | Python: pin the validated address for OpenAPI plugin requests |
| Lyellr88/marm-memory | [#192](https://github.com/Lyellr88/marm-memory/pull/192) | PR | merged | test(docker): exposed mode authenticates, and MARM's managed Docker path never reaches the keyless fallback (#170 item 5) |
| ip2a/mcpstore | [#56](https://github.com/ip2a/mcpstore/issues/56) | issue | open | npm CLI install is broken: README names an unpublished package, and @ip2a/mcpstore ships no bin |
| bobmatnyc/claude-mpm | [#961](https://github.com/bobmatnyc/claude-mpm/pull/961) | PR | closed | docs: trusty-memory and trusty-search are cargo crates, not uv tools |
| mixelpixx/Konnect | [#416](https://github.com/mixelpixx/Konnect/pull/416) | PR | merged | fix(placement): stop scoring connector filter caps as decoupling defects |
| Lyellr88/marm-memory | [#185](https://github.com/Lyellr88/marm-memory/pull/185) | PR | merged | test(docker): the healthcheck could never report unhealthy (#170 item 5) |
| google/adk-python | [#6980](https://github.com/google/adk-python/issues/6980) | issue | closed | AutoTracingPlugin rebinds what getmembers() returns, not what the class holds: @staticmethod becomes an instance method, @classmethod is never traced, base methods get pinned onto subclasses |
| microsoft/semantic-kernel | [#14355](https://github.com/microsoft/semantic-kernel/pull/14355) | PR | open | Python: document connector extras and optional dependency compatibility |
| Lyellr88/marm-memory | [#183](https://github.com/Lyellr88/marm-memory/pull/183) | PR | merged | ci: build the image on PRs and run the docker-marked tests (#170 item 1) |
| purarue/google_takeout_parser | [#97](https://github.com/purarue/google_takeout_parser/issues/97) | issue | open | html activity: file_dt is taken from the file's mtime, which does not survive copying (silent 1h offset) |
| zackproser/pr-babysitter | [#1](https://github.com/zackproser/pr-babysitter/issues/1) | issue | open | field notes from a month of running the same class of tool (digest drift, dead-mechanism silence, tombstones) |
| knowsuchagency/mcp2cli | [#107](https://github.com/knowsuchagency/mcp2cli/pull/107) | PR | closed | docs: bake example used an npm package that does not exist |
| runesleo/x-reader | [#25](https://github.com/runesleo/x-reader/pull/25) | PR | closed | docs: point Claude Code MCP setup at the file Claude Code reads |
| topoteretes/cognee-community | [#170](https://github.com/topoteretes/cognee-community/pull/170) | PR | closed | feat(connector): Reddit data-source connector (cognee#4811) |
| anthropics/claude-code | [#90962](https://github.com/anthropics/claude-code/issues/90962) | issue | open | [BUG] Windows: Write of a new .ps1 with non-ASCII text emits no BOM; PowerShell 5.1 parses it as ANSI |
| topoteretes/cognee-community | [#166](https://github.com/topoteretes/cognee-community/pull/166) | PR | closed | feat(connector): Telegram data-source connector (cognee#4730) |
| topoteretes/cognee-community | [#165](https://github.com/topoteretes/cognee-community/pull/165) | PR | closed | feat(connector): Obsidian vault data-source connector (cognee#4725) |
| getzep/graphiti | [#1810](https://github.com/getzep/graphiti/pull/1810) | PR | open | feat(mcp): surface ranker, scores, and invalidated-fact counts in search results (#1645) |
| Lyellr88/marm-memory | [#181](https://github.com/Lyellr88/marm-memory/pull/181) | PR | merged | fix(scripts): repair smoke_embedding_chunking against the v2.14.0 chunk profiles |
| anthropics/claude-code | [#90533](https://github.com/anthropics/claude-code/issues/90533) | issue | closed | Scheduled tasks: one string fireAt (written by the app's own update_scheduled_task MCP) makes loadScheduledTasksFromDisk reject the whole registry — all routines silently stop |
| google/adk-python | [#6941](https://github.com/google/adk-python/issues/6941) | issue | closed | Session id is normalized on write but not on read: after bfeb04c a padded id creates a session that cannot be read, deleted, or re-created (in_memory and sqlite, incl. the adk web / adk run store) |
| punkpeye/fastmcp | [#344](https://github.com/punkpeye/fastmcp/pull/344) | PR | merged | docs(oauth): the "Cannot find module" fix suggested a broken import |
| Lyellr88/marm-memory | [#180](https://github.com/Lyellr88/marm-memory/pull/180) | PR | merged | docs(pypi): make the PyPI README's links absolute so they resolve |
| TsinghuaC3I/Awesome-Memory-for-Agents | [#38](https://github.com/TsinghuaC3I/Awesome-Memory-for-Agents/pull/38) | PR | merged | Product & Project: add sqlite-graph-memory (wikilink graph + SQLite, no graph DB) |
| aristoapp/awesome-second-brain | [#54](https://github.com/aristoapp/awesome-second-brain/pull/54) | PR | closed | watchlist: add CharmOS (humans + agents in one relationship record on a local vault) |
| Yigtwxx/awesome-claude-multi-agent | [#3](https://github.com/Yigtwxx/awesome-claude-multi-agent/pull/3) | PR | closed | Memory, State, and Communication: add claw-consensus (cross-machine consensus + dual-rail bus) |
| mex-memory/mex | [#148](https://github.com/mex-memory/mex/pull/148) | PR | closed | fix(cli): apply the documented `mex timeline --type` filter |
| michellzappa/headroom | [#31](https://github.com/michellzappa/headroom/issues/31) | issue | closed | v2.0.8 leaves a systematic -3.2%: partial usage snapshots under one message.id (972 files, 969 of them subagents) |
| huggingface/trl | [#6941](https://github.com/huggingface/trl/issues/6941) | issue | closed | publish.yml cannot tell a release bump from a dev bump — the v1.12.0 upload reproduces at v1.13 |
| anthropics/claude-code | [#89840](https://github.com/anthropics/claude-code/issues/89840) | issue | closed | [Design] Scheduled tasks are stored in two places and only one is disposable — the prompts survive a wipe, the schedule does not |
| Dicklesworthstone/post_compact_reminder | [#5](https://github.com/Dicklesworthstone/post_compact_reminder/issues/5) | issue | closed | data: what the reminder can't restore - 354-compaction measurements + a composable pre-compact block |
| lufox-digital/retro-skill | [#78](https://github.com/lufox-digital/retro-skill/issues/78) | issue | closed | idea trade: end the retro by emitting a ready /compact paste-block (measurements attached) |
| anthropics/claude-code | [#89797](https://github.com/anthropics/claude-code/issues/89797) | issue | open | [DATA] Compaction customization: 354-compaction measurement set + verified inline-block workaround (canon threads are locked) |
| langchain-ai/langgraph | [#8722](https://github.com/langchain-ai/langgraph/issues/8722) | issue | open | Conformance detector counts an override-that-raises as an implementation: SqliteSaver scores NONE (0/3) |
| anthropics/anthropic-sdk-typescript | [#1164](https://github.com/anthropics/anthropic-sdk-typescript/issues/1164) | issue | closed | BetaMessageStream: compaction_delta coerces a null content into the literal string "null", and a null encrypted_content erases the established checkpoint |
| google/adk-python | [#6887](https://github.com/google/adk-python/issues/6887) | issue | closed | InMemorySessionService.create_session() checks for a duplicate id before trimming it, so a whitespace-padded id silently overwrites an existing session instead of raising AlreadyExistsError |
| michellzappa/headroom | [#28](https://github.com/michellzappa/headroom/issues/28) | issue | closed | Claude token history counts one assistant message once per content block (x2.12 measured on a real log tree) |
| modelcontextprotocol/go-sdk | [#1196](https://github.com/modelcontextprotocol/go-sdk/pull/1196) | PR | merged | docs: make the protocol.md table of contents resolve |
| qualixar/superlocalmemory | [#126](https://github.com/qualixar/superlocalmemory/pull/126) | PR | closed | docs: npx route for the mcp-remote bridge, with the config that matches it |
| Joe-B-Security/awesome-prompt-injection | [#86](https://github.com/Joe-B-Security/awesome-prompt-injection/pull/86) | PR | closed | Add agent-leash (plan-vs-authorize containment) to Tools |
| OWASP/www-project-mcp-top-10 | [#55](https://github.com/OWASP/www-project-mcp-top-10/pull/55) | PR | open | MCP03: add plan-vs-authorize containment control + attack/defense reference |
| zilliztech/memsearch | [#695](https://github.com/zilliztech/memsearch/pull/695) | PR | merged | perf(hooks): refresh the PyPI check off the session-start blocking path (#676) |
| deepseek-ai/DeepEP | [#733](https://github.com/deepseek-ai/DeepEP/issues/733) | issue | open | get_env<int> returns an uninitialized value when an env var is set to a non-numeric string (EP_BUFFER_DEBUG=false reads as true) |
| qualixar/superlocalmemory | [#122](https://github.com/qualixar/superlocalmemory/pull/122) | PR | closed | docs: mcp-remote bridge install names a package that does not exist on npm |
| TeleAI-UAGI/Awesome-Agent-Memory | [#83](https://github.com/TeleAI-UAGI/Awesome-Agent-Memory/pull/83) | PR | merged | Add claude-memory-tidy to Emerging projects (Open-Source) |
| agno-agi/agno | [#9610](https://github.com/agno-agi/agno/issues/9610) | issue | closed | [Bug] four cookbook imports do not resolve (vertexai Claude, agno.storage GCSJsonDb) |
| evalstate/fast-agent | [#926](https://github.com/evalstate/fast-agent/pull/926) | PR | closed | fix(mcp): route listen-channel messages through the shared ping tally |
| QwenLM/qwen-code | [#9414](https://github.com/QwenLM/qwen-code/pull/9414) | PR | merged | fix(core): do not claim a question host in stream-json direct mode |
| UKGovernmentBEIS/inspect_ai | [#4924](https://github.com/UKGovernmentBEIS/inspect_ai/issues/4924) | issue | closed | Eval-level config is written back onto the Task object and leaks into the next eval of that object |
| AlexMili/Awesome-MCP | [#168](https://github.com/AlexMili/Awesome-MCP/pull/168) | PR | merged | Add mcp-daemon-diet to Tools |
| kirr-simakovs/AntonyDzi | [#7](https://github.com/kirr-simakovs/AntonyDzi/issues/7) | issue | open | Follow-up R&D questions: quota-constrained routing, semantic loop-detection, cross-machine consensus, DAG revision |
| kirr-simakovs/AntonyDzi | [#6](https://github.com/kirr-simakovs/AntonyDzi/issues/6) | issue | open | RnD ask: competitive landscape for agent-marketplace / AI-IDE plugin play (openrouter / sakana-fugu class) |
| kirr-simakovs/AntonyDzi | [#4](https://github.com/kirr-simakovs/AntonyDzi/issues/4) | issue | closed | No reference pattern for a visual roadmap built from 500-1000 sessions |
| kirr-simakovs/AntonyDzi | [#5](https://github.com/kirr-simakovs/AntonyDzi/issues/5) | issue | open | Token quota burns in 2-3 days across 3 machines managing 500-1000 sessions |
| kirr-simakovs/AntonyDzi | [#2](https://github.com/kirr-simakovs/AntonyDzi/issues/2) | issue | closed | Mining top-10 recurring problems out of 100-300 session logs |
| kirr-simakovs/AntonyDzi | [#3](https://github.com/kirr-simakovs/AntonyDzi/issues/3) | issue | closed | External peer onboarding: max-settings agent guide + read-only CRM + anti-injection module |
| kirr-simakovs/AntonyDzi | [#1](https://github.com/kirr-simakovs/AntonyDzi/issues/1) | issue | closed | Ultracode: 5h session cap + faster token burn vs Codex |
| deepset-ai/haystack-integrations | [#566](https://github.com/deepset-ai/haystack-integrations/pull/566) | PR | merged | docs: add discontinuation note to the Meta Llama API integration tile |
| mixelpixx/Konnect | [#199](https://github.com/mixelpixx/Konnect/pull/199) | PR | merged | fix(plugin): keep the server PID record correct across sessions and reap on exit |
| google/adk-python | [#6728](https://github.com/google/adk-python/issues/6728) | issue | closed | SqliteSessionService persists state deltas with json_patch (RFC 7396), so nested dict values are merged and None values are dropped — unlike every other session service |
| plur-ai/plur | [#915](https://github.com/plur-ai/plur/issues/915) | issue | closed | pip install plur-ai has never worked: PyPI publish fails with invalid-publisher, and the plur-ai publish workflow is disabled |
| virgiliojr94/book-to-skill | [#163](https://github.com/virgiliojr94/book-to-skill/pull/163) | PR | merged | docs(install): install the CLI from the repo — book-to-skill is not on PyPI |
| UKGovernmentBEIS/inspect_ai | [#4885](https://github.com/UKGovernmentBEIS/inspect_ai/pull/4885) | PR | closed | fix(eval): record Task(approval=...) policies in the eval log config |
| agno-agi/agno | [#9570](https://github.com/agno-agi/agno/issues/9570) | issue | open | [Bug] MCPTools(cache_results=True) never hits the cache and leaves one file per call that nothing removes |
| hesreallyhim/awesome-claude-code | [#2526](https://github.com/hesreallyhim/awesome-claude-code/issues/2526) | issue | open | [Resource]: Second Brain Starter Kit |
| BytePioneer-AI/codex-host | [#17](https://github.com/BytePioneer-AI/codex-host/issues/17) | issue | closed | README claims MIT but there is no LICENSE file / README 声称 MIT，但仓库没有 LICENSE 文件 |
| VoltAgent/claude-code-skills | [#896](https://github.com/VoltAgent/claude-code-skills/pull/896) | PR | closed | Add skill: tonydzi/second-brain-skills |
| evalstate/fast-agent | [#918](https://github.com/evalstate/fast-agent/issues/918) | issue | closed | Documented install (uv tool install -U fast-agent-mcp) sticks at 0.9.30: 0.10.x pins a fastmcp-slim pre-release |
| modelcontextprotocol/go-sdk | [#1159](https://github.com/modelcontextprotocol/go-sdk/pull/1159) | PR | merged | docs: fix four dead links to the Multi Round-Trip Requests section |
| punkpeye/fastmcp | [#325](https://github.com/punkpeye/fastmcp/pull/325) | PR | merged | fix(edge): answer JSON-mode POSTs whose requests are never answered |
| anthropics/claude-agent-sdk-python | [#1200](https://github.com/anthropics/claude-agent-sdk-python/issues/1200) | issue | open | A single JSONL record larger than the 64 KiB lite window silently drops first_prompt and cwd, and makes list_sessions_from_store() disagree with itself |
| obra/superpowers | [#2124](https://github.com/obra/superpowers/issues/2124) | issue | closed | independent pre-registered benchmark includes superpowers — design critique welcome before runs start (2026-08-12) |
| cristicretu/diri | [#52](https://github.com/cristicretu/diri/pull/52) | PR | merged | docs: add a keyboard shortcuts reference (#36) |
| PrefectHQ/fastmcp | [#4819](https://github.com/PrefectHQ/fastmcp/issues/4819) | issue | closed | Malformed-key warning misses keys whose resource URI contains '@' |
| openai/openai-agents-python | [#4360](https://github.com/openai/openai-agents-python/pull/4360) | PR | closed | fix(apply-diff): accept the stacked @@ headers the tool description asks for |
| anthropics/claude-agent-sdk-python | [#1191](https://github.com/anthropics/claude-agent-sdk-python/issues/1191) | issue | open | rename_session() and tag_session() are silently lost once the session grows: list_sessions() only scans the first and last 64 KiB |
| pydantic/pydantic-ai | [#7354](https://github.com/pydantic/pydantic-ai/issues/7354) | issue | closed | `pydantic-ai-slim[cerebras]` does not exist, and the resulting ImportError recommends it |
| agno-agi/agno | [#9498](https://github.com/agno-agi/agno/pull/9498) | PR | merged | fix: repair four imports that do not resolve in cookbooks |
| cristicretu/diri | [#26](https://github.com/cristicretu/diri/pull/26) | PR | merged | ci: sample the stack when the skipped tests hang on a runner (#1) |
| pydantic/pydantic-ai | [#7352](https://github.com/pydantic/pydantic-ai/pull/7352) | PR | closed | Add the missing `cerebras` optional group to `pydantic-ai-slim` |
| GetBindu/awesome-claude-code-and-skills | [#147](https://github.com/GetBindu/awesome-claude-code-and-skills/pull/147) | PR | closed | Add claude-memory-tidy to Memory & Context Management |
| google/adk-go | [#1299](https://github.com/google/adk-go/pull/1299) | PR | merged | fix(configurable): apply config_path containment to workflow node refs |
| microsoft/agent-framework | [#7581](https://github.com/microsoft/agent-framework/pull/7581) | PR | closed | Python: bind tool-approval responses to surfaced approval requests (#7383) |
| Kholomyanskiy/anss-standard | [#1](https://github.com/Kholomyanskiy/anss-standard/issues/1) | issue | closed | Обратная связь по ANSS от команды, которая его взяла и не раскатала (с цифрами) |
| ant-research/awesome-mllm-guardrails | [#5](https://github.com/ant-research/awesome-mllm-guardrails/pull/5) | PR | merged | Guardrail Frameworks: add verbatim-citation-gate (deterministic, fail-closed) |
| WangRongsheng/awesome-LLM-resources | [#183](https://github.com/WangRongsheng/awesome-LLM-resources/pull/183) | PR | closed | Evaluation: add verbatim-citation-gate (deterministic citation check) |
| jxzhangjhu/Awesome-LLM-RAG | [#45](https://github.com/jxzhangjhu/Awesome-LLM-RAG/pull/45) | PR | merged | RAG Evaluation: add verbatim-citation-gate (deterministic pre-filter) |
| UKGovernmentBEIS/inspect_ai | [#4769](https://github.com/UKGovernmentBEIS/inspect_ai/pull/4769) | PR | merged | fix(scorer): decide a grader panel by strict majority, not mode |
| pydantic/logfire | [#2197](https://github.com/pydantic/logfire/pull/2197) | PR | merged | docs: drop install extras logfire does not have |
| modelcontextprotocol/go-sdk | [#1148](https://github.com/modelcontextprotocol/go-sdk/pull/1148) | PR | merged | docs: quick start `go get` leaves the module unbuildable |
| openai/openai-cookbook | [#2922](https://github.com/openai/openai-cookbook/issues/2922) | issue | closed | [FEATURE] Recipe: gate research/agent output on proof-of-work (0 searches, 0 citations) before consuming it |
| google-gemini/cookbook | [#1314](https://github.com/google-gemini/cookbook/issues/1314) | issue | closed | Example request: handling free-tier 429s so a failed call degrades to "unverified", not to a pass |
| letta-ai/trajectory | [#40](https://github.com/letta-ai/trajectory/issues/40) | issue | open | claude-code: resumed transcripts re-emit tool calls under a `__2` id, so the duplicate never collapses under record_id dedup |
| pydantic/pydantic-ai | [#7133](https://github.com/pydantic/pydantic-ai/issues/7133) | issue | open | `cost_limit` silently stops covering part of a run when only some responses can be priced |
| aloth/awesome-ai-agents | [#31](https://github.com/aloth/awesome-ai-agents/issues/31) | issue | closed | Add agent-leash (LEASH-8) — asking first: 2 stars, below your bar |
| LLMSecurity/awesome-agent-skills-security | [#47](https://github.com/LLMSecurity/awesome-agent-skills-security/pull/47) | PR | closed | Benchmarks: add agent-runtime-integrity-bench (silent state-integrity violations in agent runtimes) |
| openai/openai-agents-python | [#4173](https://github.com/openai/openai-agents-python/pull/4173) | PR | closed | fix(trimmer): preview structured tool outputs from their text parts |
| chigwell/telegram-mcp | [#181](https://github.com/chigwell/telegram-mcp/pull/181) | PR | closed | docs: document the MCP_TRANSPORT=sse shared server (fixes the 'one instance per agent' surprise in #50) |
| punkpeye/fastmcp | [#311](https://github.com/punkpeye/fastmcp/pull/311) | PR | merged | docs: fix the advanced OAuth example so it compiles |
| modelcontextprotocol/go-sdk | [#1142](https://github.com/modelcontextprotocol/go-sdk/pull/1142) | PR | merged | docs: fix the streamable client snippet to use (*Client).Connect |
| UKGovernmentBEIS/inspect_ai | [#4721](https://github.com/UKGovernmentBEIS/inspect_ai/issues/4721) | issue | closed | model_graded_qa(model=[...]): a grader that fails to parse shrinks the panel, and `mode` then decides the sample by list order |
| simonw/mcp-explorer | [#2](https://github.com/simonw/mcp-explorer/issues/2) | issue | open | -a values are JSON-coerced when the schema has no type for that property ("3.10" -> 3.1) |
| DannyMac180/sol-advisor | [#1](https://github.com/DannyMac180/sol-advisor/issues/1) | issue | open | Runtime inspector exits 0 with null sandbox_policy_type; verify.sh needs an undocumented Python 3.11+ |
| GetBindu/awesome-claude-code-and-skills | [#135](https://github.com/GetBindu/awesome-claude-code-and-skills/pull/135) | PR | closed | Configuration & Templates: add claude-bible |
| wearetyomsmnv/Awesome-LLMSecOps | [#53](https://github.com/wearetyomsmnv/Awesome-LLMSecOps/pull/53) | PR | merged | Agentic security: add LEASH-8 control model |
| TeleAI-UAGI/Awesome-Agent-Memory | [#74](https://github.com/TeleAI-UAGI/Awesome-Agent-Memory/pull/74) | PR | merged | Add sqlite-graph-memory to Emerging projects |
| basicmachines-co/basic-memory | [#1179](https://github.com/basicmachines-co/basic-memory/pull/1179) | PR | merged | fix(integrations): stop bm subprocesses inheriting Hermes's Python env |
| paradigms-of-intelligence/morpho | [#2](https://github.com/paradigms-of-intelligence/morpho/issues/2) | issue | open | test_arithm cannot verify adders at n >= 64 bits (int64 overflow), though the engine itself is correct there |
| mila-iqia/skills | [#6](https://github.com/mila-iqia/skills/pull/6) | PR | closed | Add evals-tools plugin with judge-panel skill (cheap detector -> LLM judge triage) |
| xai-org/xai-cookbook | [#49](https://github.com/xai-org/xai-cookbook/pull/49) | PR | closed | [Content] Defending Grok Agents Against Prompt Injection in Tool Results |
| xai-org/xai-cookbook | [#48](https://github.com/xai-org/xai-cookbook/pull/48) | PR | closed | [Content] Evaluating Grok Applications: Deterministic Checks + LLM-as-Judge |
| xai-org/xai-cookbook | [#46](https://github.com/xai-org/xai-cookbook/pull/46) | PR | closed | [Content] Grounded RAG with Verifiable Citations (Grok) |
| karpathy/nanochat | [#814](https://github.com/karpathy/nanochat/pull/814) | PR | closed | read-arxiv-paper skill: handle the URL and archive shapes arxiv actually serves |
| topoteretes/awesome-ai-memory | [#68](https://github.com/topoteretes/awesome-ai-memory/pull/68) | PR | closed | Add SQLite Graph Memory to Memory tools |
| InftyAI/Awesome-LLMOps | [#503](https://github.com/InftyAI/Awesome-LLMOps/pull/503) | PR | merged | Add Verbatim Citation Gate to RAG |
| benchflow-ai/awesome-evals | [#63](https://github.com/benchflow-ai/awesome-evals/pull/63) | PR | closed | 5c: add Verbatim Citation Gate (RAG / retrieval evaluation) |
| currentslab/awesome-vector-search | [#63](https://github.com/currentslab/awesome-vector-search/pull/63) | PR | closed | Add SQLite Graph Memory to Library |
| agentrust-io/awesome-ai-governance | [#49](https://github.com/agentrust-io/awesome-ai-governance/pull/49) | PR | closed | Add LEASH-8 to Industry Reports & Guidance |
| nibzard/awesome-agentic-patterns | [#124](https://github.com/nibzard/awesome-agentic-patterns/issues/124) | issue | closed | Pattern Reviewer fails on all fork PRs: action checks the PR author's write permission |
| ucsb-mlsec/Awesome-Agent-Security | [#14](https://github.com/ucsb-mlsec/Awesome-Agent-Security/pull/14) | PR | closed | Blue-teaming: add LEASH-8 under Agent privilege management |
| Danielskry/Awesome-RAG | [#136](https://github.com/Danielskry/Awesome-RAG/pull/136) | PR | closed | Add SQLite Graph Memory to Advanced Approaches |
| Yigtwxx/awesome-rag-production | [#73](https://github.com/Yigtwxx/awesome-rag-production/pull/73) | PR | merged | Add Verbatim Citation Gate to Evaluation & Benchmarking |
| IAAR-Shanghai/Awesome-AI-Memory | [#133](https://github.com/IAAR-Shanghai/Awesome-AI-Memory/pull/133) | PR | merged | Add SQLite Graph Memory to Systems and Open Sources |
| Jenqyang/Awesome-AI-Agents | [#406](https://github.com/Jenqyang/Awesome-AI-Agents/pull/406) | PR | merged | Add claude-consensus (multi-machine agent consensus) |
| nibzard/awesome-agentic-patterns | [#122](https://github.com/nibzard/awesome-agentic-patterns/pull/122) | PR | merged | Add: dual-rail-message-delivery |
| microsoft/semantic-kernel | [#14199](https://github.com/microsoft/semantic-kernel/pull/14199) | PR | closed | Python: Add experimental FunctionAuthorizationFilter for auto function invocation (runtime authorization, argument-bound approvals) |
| anthropics/claude-cookbooks | [#799](https://github.com/anthropics/claude-cookbooks/pull/799) | PR | open | fix: convert remaining broken sre_bot_slack.py links in SRE cookbook |
| anthropics/skills | [#1479](https://github.com/anthropics/skills/pull/1479) | PR | closed | Add plan-file-hygiene skill (addresses #1417) |
| google-gemini/cookbook | [#1296](https://github.com/google-gemini/cookbook/pull/1296) | PR | merged | Add example: check citation faithfulness in RAG |
| openai/openai-cookbook | [#2880](https://github.com/openai/openai-cookbook/pull/2880) | PR | open | Add cookbook: check citation faithfulness in RAG with a zero-token gate |
| mistralai/cookbook | [#376](https://github.com/mistralai/cookbook/pull/376) | PR | closed | Add citation faithfulness check notebook (RAG) |
| cohere-ai/cohere-developer-experience | [#783](https://github.com/cohere-ai/cohere-developer-experience/pull/783) | PR | closed | Add Citation Faithfulness Check notebook (RAG cookbook) |
| QwenLM/Qwen-Agent | [#928](https://github.com/QwenLM/Qwen-Agent/pull/928) | PR | closed | feat(examples): deterministic guard against fabricated tool results (#737) |
| deepset-ai/haystack | [#12142](https://github.com/deepset-ai/haystack/pull/12142) | PR | closed | feat: add CitationConsistencyChecker — deterministic, zero-token RAG citation validator |
| huggingface/cookbook | [#366](https://github.com/huggingface/cookbook/pull/366) | PR | open | Add self-verifying search agent recipe |
| google/adk-python-community | [#173](https://github.com/google/adk-python-community/pull/173) | PR | closed | feat: add AuthorityRoutingPlugin for ADVISE/EXECUTE/DEFER/STOP tool authority |
| google/adk-python-community | [#172](https://github.com/google/adk-python-community/pull/172) | PR | closed | feat(plugins): add AuthorityRoutingPlugin (ADVISE/EXECUTE/DEFER/STOP) |
| google/adk-python-community | [#171](https://github.com/google/adk-python-community/issues/171) | issue | open | feat(plugins): add AuthorityRoutingPlugin — pre-execution authority posture (ADVISE/EXECUTE/DEFER/STOP) |
| xai-org/xai-cookbook | [#45](https://github.com/xai-org/xai-cookbook/pull/45) | PR | closed | [Content] Deterministic Guardrails for Grok Tool Calls |
| QwenLM/Qwen-Agent | [#927](https://github.com/QwenLM/Qwen-Agent/pull/927) | PR | closed | feat(examples): RAG with verifiable citations for the Assistant |
| anthropics/skills | [#1460](https://github.com/anthropics/skills/pull/1460) | PR | closed | Add reasoning-quality-gate skill |
| anthropics/claude-cookbooks | [#789](https://github.com/anthropics/claude-cookbooks/pull/789) | PR | closed | feat(evals): citation-faithfulness evals — catching hallucinated support |
| anthropics/claude-agent-sdk-demos | [#70](https://github.com/anthropics/claude-agent-sdk-demos/pull/70) | PR | closed | Add verified-ops-agent: Python demo of propose → adversarially verify → gated apply |
| anthropics/claude-cookbooks | [#788](https://github.com/anthropics/claude-cookbooks/pull/788) | PR | closed | Add pipeline vs barrier sub-agent composition cookbook (addresses #721) |
| anthropics/claude-cookbooks | [#787](https://github.com/anthropics/claude-cookbooks/pull/787) | PR | closed | feat(agents): add authority routing pattern (ADVISE / EXECUTE / DEFER / STOP) |
| anthropics/claude-cookbooks | [#784](https://github.com/anthropics/claude-cookbooks/pull/784) | PR | closed | feat(agents): add multi-agent consensus & verification pattern |
| anthropics/claude-cookbooks | [#778](https://github.com/anthropics/claude-cookbooks/pull/778) | PR | closed | feat(patterns/agents): coordinating agents that don't share memory (message-bus consensus + liveness) |
| anthropics/claude-code | [#74055](https://github.com/anthropics/claude-code/issues/74055) | issue | closed | [BUG] Scheduler catch-up storm on restart: re-fires daily tasks and runs enabled:false tasks (ghost fires, lastRunAt not updated) |

## Participation in other people's threads

| Repository | # | Title |
|---|---|---|
| google/adk-go | [#3110](https://github.com/google/adk-go/pull/3110) | fix(model): send nullable as a JSON Schema null |
| doobidoo/mcp-memory-service | [#2327](https://github.com/doobidoo/mcp-memory-service/pull/2327) | fix: macOS installer import of service_utils |
| QwenLM/qwen-code | [#21833](https://github.com/QwenLM/qwen-code/pull/21833) | test(managed-agent): pin 32MiB compaction candidate reassembly cap |
| doobidoo/mcp-memory-service | [#2309](https://github.com/doobidoo/mcp-memory-service/pull/2309) | feat(graph): record evidence on fixes edges and mark remedies in memory_explore |
| mixelpixx/KiCAD-MCP-Server | [#716](https://github.com/mixelpixx/KiCAD-MCP-Server/pull/716) | fix(ipc): set text size and stroke in add_text |
| NousResearch/hermes-agent | [#173578](https://github.com/NousResearch/hermes-agent/issues/173578) | [Bug] Cron jitter can skip nine five-minute runs when grace_minutes overrides the cadence bound |
| anthropics/claude-code | [#118930](https://github.com/anthropics/claude-code/issues/118930) | Subagents: add a cache breakpoint after the CLAUDE.md / memory block so parallel workers can share it |
| shuxiachai/academic-commercialization-agent | [#1152](https://github.com/shuxiachai/academic-commercialization-agent/issues/1152) | Search titles and abstracts, not full text, when asking OpenAlex for a topic's most-cited papers |
| anthropics/claude-code | [#118805](https://github.com/anthropics/claude-code/issues/118805) | Claude loses standing instructions in long sessions |
| cristicretu/diri | [#1514](https://github.com/cristicretu/diri/pull/1514) | Odin: an agent can steer its child's running turn |
| anthropics/claude-agent-sdk-python | [#1682](https://github.com/anthropics/claude-agent-sdk-python/pull/1682) | fix: pass through JSON Schema tool dicts that omit "properties" |
| browser-use/browser-use | [#6723](https://github.com/browser-use/browser-use/issues/6723) | Glob pattern matching in allowed_domains crosses domain-label boundaries |
| browser-use/browser-use | [#6722](https://github.com/browser-use/browser-use/issues/6722) | Full-URL allowed_domains patterns matched by unbounded string prefix |
| anthropics/anthropic-sdk-python | [#2165](https://github.com/anthropics/anthropic-sdk-python/pull/2165) | fix(parse): handle prefixItems and boolean items in transform_schema |
| anthropics/claude-agent-sdk-python | [#1673](https://github.com/anthropics/claude-agent-sdk-python/pull/1673) | fix(sessions): pick JSON string fields by position, not spacing |
| volcengine/OpenViking | [#9521](https://github.com/volcengine/OpenViking/pull/9521) | fix(plugins): distinguish empty recall after retrieval errors from a clean miss |
| eugeniughelbur/obsidian-second-brain | [#485](https://github.com/eugeniughelbur/obsidian-second-brain/pull/485) | Honor CLAUDE_CONFIG_DIR in the skill installer and the Cursor hooks script |
| lancedb/lancedb | [#6026](https://github.com/lancedb/lancedb/issues/6026) | Rust RRFReranker accepts invalid k values and returns meaningless scores |
| browser-use/browser-use | [#6709](https://github.com/browser-use/browser-use/issues/6709) | Bug: Cost estimation incorrectly falls back to the requested model's price for a different model sharing the same prefix |
| openai/openai-agents-python | [#6760](https://github.com/openai/openai-agents-python/issues/6760) | Responses streaming loses final output and usage when a transport read fails after response.completed |
| doobidoo/mcp-memory-service | [#2255](https://github.com/doobidoo/mcp-memory-service/pull/2255) | fix(ingestion): keep short sections and ignore headers inside code fences |
| anthropics/claude-code | [#117390](https://github.com/anthropics/claude-code/issues/117390) | Claude cannot report the user's token usage or credit balance, despite a standing request to do so after every task |
| anthropics/claude-agent-sdk-python | [#1651](https://github.com/anthropics/claude-agent-sdk-python/pull/1651) | fix(transport): handle invalid UTF-8 bytes in CLI stderr/stdout without blocking |
| mistralai/mistral-vibe | [#1893](https://github.com/mistralai/mistral-vibe/issues/1893) | bug: "Session is already open" has no safe recovery — reclaim stale leases automatically, name the holder in the error, and add a force/unlock option |
| openai/openai-agents-python | [#6735](https://github.com/openai/openai-agents-python/issues/6735) | Feature: per-call tool execution records on run results (did the tool run, and how did it end?) |
| anthropics/claude-code | [#116934](https://github.com/anthropics/claude-code/issues/116934) | [BUG] Since VS Code extension 2.1.346, tool results (Bash) are 3–7× larger and context grows ~2.4× faster per call; rolling back to 2.1.339 restores normal behaviour |
| QwenLM/qwen-code | [#20072](https://github.com/QwenLM/qwen-code/pull/20072) | perf(managed-agent): renew a Hosted activation with one head write |
| Jason-Vaughan/TangleClaw | [#3700](https://github.com/Jason-Vaughan/TangleClaw/issues/3700) | feat(memory): Cross-session FTS5 + lineage-graph history search (`tc history search`), primer awareness & Antigravity/Grok transcript adapters |
| eugeniughelbur/obsidian-second-brain | [#472](https://github.com/eugeniughelbur/obsidian-second-brain/pull/472) | Keep text above the first dated header when migrating log.md |
| eugeniughelbur/obsidian-second-brain | [#469](https://github.com/eugeniughelbur/obsidian-second-brain/issues/469) | [Feature] Read `index.md` first only while it is small; in a large vault, search first and read the one section needed |
| QwenLM/qwen-code | [#19919](https://github.com/QwenLM/qwen-code/issues/19919) | bug(serve): http-bridge restore-settlement quarantine has no drain deadline — permanently blocks new session create/load/resume until daemon restart |
| oraios/serena | [#2344](https://github.com/oraios/serena/issues/2344) | `serena-hooks activate` tells the agent to call `activate_project`, which single-project mode removes |
| openclaw/openclaw | [#217966](https://github.com/openclaw/openclaw/issues/217966) | `security audit` assumes an unset `gateway.bind` is loopback inside containers, where the Gateway binds 0.0.0.0 |
| BerriAI/litellm | [#57882](https://github.com/BerriAI/litellm/issues/57882) | [Bug]: MCP OAuth with n8n fails when automatically requesting all advertised scopes — Incorrect padding / Authentication incomplete |
| anthropics/claude-code | [#116109](https://github.com/anthropics/claude-code/issues/116109) | Auto-compact near 400K on 1M models (2.1.334) made long multi-day sessions noticeably worse |
| eugeniughelbur/obsidian-second-brain | [#459](https://github.com/eugeniughelbur/obsidian-second-brain/pull/459) | fix(mcp): merge a frontmatter block in save_note content instead of writing a second |
| google/adk-go | [#2899](https://github.com/google/adk-go/pull/2899) | fix(agenttool): allow concurrent artifact saves |
| UKGovernmentBEIS/inspect_ai | [#7237](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7237) | fix: krippendorff_alpha() no longer fails an eval with epochs or treats distinct string labels as equal |
| anthropics/claude-agent-sdk-python | [#1611](https://github.com/anthropics/claude-agent-sdk-python/pull/1611) | fix(sessions): start appended metadata on its own line when the transcript has no trailing newline |
| doobidoo/mcp-memory-service | [#2219](https://github.com/doobidoo/mcp-memory-service/issues/2219) | [Bug]: Dashboard navigation icons disappear when translations are applied |
| codemie-ai/codemie-code | [#978](https://github.com/codemie-ai/codemie-code/pull/978) | fix(analytics): keep sessions across a destination move or daemon restart, skip Cowork while off |
| doobidoo/mcp-memory-service | [#2215](https://github.com/doobidoo/mcp-memory-service/pull/2215) | fix(mcp): set CallToolResult.isError=True on unknown tool call |
| anthropics/claude-agent-sdk-python | [#1593](https://github.com/anthropics/claude-agent-sdk-python/pull/1593) | fix(session_resume): redact hybridOauth refresh token and drop chatHistoryOauth on store-backed resume |
| doobidoo/mcp-memory-service | [#2200](https://github.com/doobidoo/mcp-memory-service/pull/2200) | fix(hooks): route search helpers through MemoryClient (#2198) |
| QwenLM/qwen-code | [#19129](https://github.com/QwenLM/qwen-code/issues/19129) | feat(telemetry): log the likely cause when cached input tokens drop |
| doobidoo/mcp-memory-service | [#2195](https://github.com/doobidoo/mcp-memory-service/pull/2195) | fix(analytics): compute co-occurring tags in the top-tags report |
| BerriAI/litellm | [#56018](https://github.com/BerriAI/litellm/pull/56018) | fix(mcp): re-initialize persistent upstream session after 404 Session not found |
| rhesis-ai/rhesis | [#3435](https://github.com/rhesis-ai/rhesis/issues/3435) | Make RHESIS_DISABLE_CONTENT_CAPTURE apply to LangChain and decorators |
| google/adk-python | [#8496](https://github.com/google/adk-python/issues/8496) | PreloadMemoryTool moves its block on every model call and defeats prompt caching on OpenAI (LiteLLM) |
| oceanbase/powercontext | [#2985](https://github.com/oceanbase/powercontext/issues/2985) | bug: embedded seekdb fails on macOS ARM64 with (1210, 'Incorrect arguments to zstd_1.3.8') under pylibseekdb 1.4.1.post2 |
| QwenLM/qwen-code | [#18968](https://github.com/QwenLM/qwen-code/pull/18968) | fix(ci): unblock the Managed MySQL gate after the unit-test repair |
| anthropics/claude-code | [#113413](https://github.com/anthropics/claude-code/issues/113413) | 2.1.334: auto-compact default cut from ~1M to ~400K on every native-1M model. Restore the full window as the default. |
| anima-research/agent-framework | [#1076](https://github.com/anima-research/agent-framework/pull/1076) | fix(mcpl): a server that goes while nothing waits on it is logged, not lost silently (#1042) |
| lancedb/lancedb | [#5316](https://github.com/lancedb/lancedb/issues/5316) | bug(python): table.update can silently store NumPy durations in the wrong unit |
| BerriAI/litellm | [#55382](https://github.com/BerriAI/litellm/pull/55382) | fix(proxy): stabilize user list pagination when sort values tie |
| anthropics/claude-cookbooks | [#1002](https://github.com/anthropics/claude-cookbooks/pull/1002) | fix(sre): allow compose flags in run_shell_command and validate docker compose subcommands |
| doobidoo/mcp-memory-service | [#2160](https://github.com/doobidoo/mcp-memory-service/pull/2160) | feat(sync): configurable TLS verification for delta-sync peers (#2153) |
| browser-use/browser-use | [#6562](https://github.com/browser-use/browser-use/issues/6562) | `--mcp` ignores `headless` from config.json's browser_profile, so an MCP client on a desktop always gets a visible Chrome |
| openai/openai-agents-python | [#6245](https://github.com/openai/openai-agents-python/issues/6245) | Sandbox memory is silently never generated when the session ID contains ":", "@" or "/" |
| eugeniughelbur/obsidian-second-brain | [#426](https://github.com/eugeniughelbur/obsidian-second-brain/pull/426) | export_okf: quote date-like and number-like text titles in yaml_val |
| openai/codex | [#64133](https://github.com/openai/codex/issues/64133) | Codex Desktop Plus: five-hour allowance exhausted ~25 minutes after reset with large inherited subagent contexts and repeated orchestration |
| anthropics/claude-code | [#112404](https://github.com/anthropics/claude-code/issues/112404) | Claude silently skipped a mandatory step of a user-defined slash command workflow across multiple runs |
| google/adk-go | [#2521](https://github.com/google/adk-go/pull/2521) | feat(memory): add a SQLite-backed memory service |
| anthropics/claude-code | [#112366](https://github.com/anthropics/claude-code/issues/112366) | [BUG] macOS: timeouts count time the Mac was asleep (MCP idle timeout, hook timeout, Bash limits) |
| doobidoo/mcp-memory-service | [#2129](https://github.com/doobidoo/mcp-memory-service/pull/2129) | fix: stop dashboard edits from being rejected as duplicates of the original |
| QwenLM/qwen-code | [#18282](https://github.com/QwenLM/qwen-code/pull/18282) | fix(triage): fall back to GITHUB_TOKEN when bot PATs are absent |
| anthropics/claude-agent-sdk-python | [#1577](https://github.com/anthropics/claude-agent-sdk-python/pull/1577) | docs: say that a deferred tool call runs at least once |
| browser-use/browser-use | [#6524](https://github.com/browser-use/browser-use/issues/6524) | A11y snapshot: prioritize open dialog/popup elements to cut tokens and avoid truncation |
| ChromeDevTools/chrome-devtools-mcp | [#3595](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3595) | fix(cli): enable off by default categories in CLI except PWA |
| mistralai/mistral-vibe | [#1625](https://github.com/mistralai/mistral-vibe/issues/1625) | bug: ACP: wait does not return after its deadline and session/cancel has no effect while a background process runs |
| anthropics/claude-agent-sdk-python | [#1576](https://github.com/anthropics/claude-agent-sdk-python/pull/1576) | fix(session): make transcript import atomic by default |
| browser-use/browser-use | [#6513](https://github.com/browser-use/browser-use/issues/6513) | Bug: MCP _Cell output buffer grows without bound for a long-running browser_exec cell |
| QwenLM/qwen-code | [#18139](https://github.com/QwenLM/qwen-code/pull/18139) | fix(core): preserve mandatory reasoning for inferred K3 |
| anthropics/claude-agent-sdk-python | [#1572](https://github.com/anthropics/claude-agent-sdk-python/issues/1572) | Secure API to access and control other Claude Code sessions |
| bytedance/deer-flow | [#8474](https://github.com/bytedance/deer-flow/pull/8474) | fix(memory): keep a sharer's restated details out of the visitor's memory |
| anthropics/claude-code | [#111470](https://github.com/anthropics/claude-code/issues/111470) | Claude Code repeatedly reports unfinished work as done; credits spent on rework; support bot won't escalate |
| topoteretes/cognee-community | [#694](https://github.com/topoteretes/cognee-community/pull/694) | fix(networkx): skip re-initialization when singleton adapter already exists |
| NVIDIA/SkillSpector | [#1161](https://github.com/NVIDIA/SkillSpector/pull/1161) | fix(ingestion): keep host Git templates out of URL scans |
| NousResearch/hermes-agent | [#158315](https://github.com/NousResearch/hermes-agent/issues/158315) | Delegated worker leaves stdio MCP servers orphaned on abnormal exit; lazy flag is bypassed by startup tool-discovery in workers |
| zhayujie/CowAgent | [#4016](https://github.com/zhayujie/CowAgent/pull/4016) | fix(subagent): treat an explicit empty tools list as no tools |
| alibaba/loongsuite-pilot | [#672](https://github.com/alibaba/loongsuite-pilot/issues/672) | Honor per-agent content settings in Kiro, DSH, Qoder CLI and Claude Code staging files |
| UKGovernmentBEIS/inspect_ai | [#6678](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6678) | feat: support overridable default grader models |
| anthropics/claude-agent-sdk-python | [#1562](https://github.com/anthropics/claude-agent-sdk-python/pull/1562) | fix(sdk-mcp): release pending request id when unsent send is cancelled |
| bytedance/deer-flow | [#8422](https://github.com/bytedance/deer-flow/pull/8422) | fix(sharing): keep imported share history out of the importer's memory |
| bytedance/deer-flow | [#8421](https://github.com/bytedance/deer-flow/issues/8421) | [bug] Continuing a shared conversation writes the sharer's statements into the importer's memory |
| BerriAI/litellm | [#52962](https://github.com/BerriAI/litellm/issues/52962) | [Bug]: Viewing logs triggers /compliance/gdpr and /compliance/eu-ai-act requests resulting in 403 ModelAccessDeniedProxyException |
| google/adk-python | [#8257](https://github.com/google/adk-python/pull/8257) | feat(sessions): store a batch of events in one transaction in DatabaseSessionService |
| openai/openai-agents-python | [#6091](https://github.com/openai/openai-agents-python/issues/6091) | Runner.run / run_streamed with Session drops in-flight and completed sibling function_calls on cancellation |
| QwenLM/qwen-code | [#17733](https://github.com/QwenLM/qwen-code/pull/17733) | test(web-shell): pin the goal marker double-click guard and refresh its design record |
| openai/openai-agents-python | [#6072](https://github.com/openai/openai-agents-python/issues/6072) | Sticky always_approve discards earlier exact rejections of the same tool, so a rejected call still runs after resume |
| anthropics/claude-agent-sdk-python | [#1547](https://github.com/anthropics/claude-agent-sdk-python/pull/1547) | fix(session-store): fix phantom sessions and the contract #4 gap that let them through |
| basicmachines-co/basic-memory | [#2126](https://github.com/basicmachines-co/basic-memory/pull/2126) | fix(sync): preserve frontmatter when adding permalink |
| browser-use/browser-use | [#6450](https://github.com/browser-use/browser-use/pull/6450) | capture: activate a headless browser's hidden tab without the 10 s try |
| browser-use/browser-use | [#6449](https://github.com/browser-use/browser-use/issues/6449) | CLI: first capture_screenshot() on a headless cdp browser waits 10 s |
| anthropics/claude-agent-sdk-python | [#1543](https://github.com/anthropics/claude-agent-sdk-python/pull/1543) | fix: reject hook entries that are not HookMatcher instead of silently dropping them |
| browser-use/browser-use | [#6412](https://github.com/browser-use/browser-use/issues/6412) | Bug: relative browser executable paths lose their directory before launch |
| openai/openai-agents-python | [#6025](https://github.com/openai/openai-agents-python/issues/6025) | Responses `incomplete` at max_output_tokens: billed usage is dropped from RunContextWrapper.usage and the trace (real api.openai.com case for #4901) |
| openai/openai-agents-python | [#6007](https://github.com/openai/openai-agents-python/issues/6007) | OpenAIResponsesCompactionSession over a limited store sends a function_call_output without its function_call |
| bytedance/deer-flow | [#8255](https://github.com/bytedance/deer-flow/issues/8255) | [bug] Plan mode cannot represent blocked or waiting work |
| QwenLM/qwen-code | [#17255](https://github.com/QwenLM/qwen-code/pull/17255) | feat(core): slim edit output and add authorized stale recovery |
| basicmachines-co/basic-memory | [#2116](https://github.com/basicmachines-co/basic-memory/pull/2116) | feat(core): add Voyage AI embedding and reranker providers |
| doobidoo/mcp-memory-service | [#1998](https://github.com/doobidoo/mcp-memory-service/issues/1998) | [Bug]: get_raw_embedding always fails with "No module named 'mcp_memory_service.server.utils.debug'" |
| doobidoo/mcp-memory-service | [#1997](https://github.com/doobidoo/mcp-memory-service/issues/1997) | [Bug]: time_expr "january 2025" ignores the year and searches the most recent January |
| anthropics/claude-agent-sdk-python | [#1528](https://github.com/anthropics/claude-agent-sdk-python/pull/1528) | fix(transport): clear stale _exit_error on reconnect and close |
| anthropics/claude-agent-sdk-python | [#1516](https://github.com/anthropics/claude-agent-sdk-python/issues/1516) | Failed/cancelled control requests leak `pending_control_responses` entries permanently |
| stablyai/orca | [#42236](https://github.com/stablyai/orca/issues/42236) | Claude hook registers PermissionRequest for every tool (`*`), so any Orca approval can satisfy a user's own "ask" guard |
| mem0ai/mem0 | [#7915](https://github.com/mem0ai/mem0/issues/7915) | hermes-plugin-mem0: fastembed (BM25 hybrid search) is unreachable from Hermes — declare it as a plugin extra |
| cohere-ai/cohere-python | [#827](https://github.com/cohere-ai/cohere-python/pull/827) | fix(aws): keep SageMaker billed usage from the response body |
| google/adk-python | [#8127](https://github.com/google/adk-python/issues/8127) | Event compaction accepts a truncated (MAX_TOKENS) or blocked (SAFETY) summary and replaces the conversation history with it |
| anthropics/claude-code | [#109426](https://github.com/anthropics/claude-code/issues/109426) | [BUG] Desktop app sets PYTHONDONTWRITEBYTECODE=1, so plugin hooks and MCP servers recompile Python on every run |
| langroid/langroid | [#1291](https://github.com/langroid/langroid/issues/1291) | Tool call cut off by max_tokens (finish_reason="length") is still executed: json_repair completes the truncated arguments |
| Nano-Collective/nanocoder | [#2172](https://github.com/Nano-Collective/nanocoder/issues/2172) | [Bug] File edit tools write in place, so a failed write can truncate the user's source file |
| xerrors/Yuxi | [#1156](https://github.com/xerrors/Yuxi/issues/1156) | [Bug] 文件重新入库后 chunk_id 的 -gN 后缀会变，旧评估基准的 gold_chunk_ids 对不上，召回直接归零 |
| Get-Concord-AI/concord-mcp | [#347](https://github.com/Get-Concord-AI/concord-mcp/issues/347) | Add Kilo Code support |
| google-gemini/gemini-cli | [#30233](https://github.com/google-gemini/gemini-cli/issues/30233) | ACP: large shell/MCP tool outputs are sent to the model untruncated, unlike the CLI |
| QwenLM/qwen-code | [#16846](https://github.com/QwenLM/qwen-code/pull/16846) | fix(managed-agent): map the resend identity conflict to 409 and pin the projection wire shape |
| doobidoo/mcp-memory-service | [#1935](https://github.com/doobidoo/mcp-memory-service/pull/1935) | fix(search): parse a from/to recall range as the whole window |
| mistralai/mistral-vibe | [#1481](https://github.com/mistralai/mistral-vibe/issues/1481) | Mistral adapter never sends prompt_cache_key, so long sessions miss the prompt cache in back-to-back streaks |
| anthropics/claude-code | [#108601](https://github.com/anthropics/claude-code/issues/108601) | Claude Code: long-running orchestrator session repeatedly acts against explicit, written, standing instructions ("oversee only", "research the standard first", "no firefighting") — across Opus 5.5 and Fable 5.1, across compactions |
| oceanbase/powercontext | [#2560](https://github.com/oceanbase/powercontext/issues/2560) | feat(integrations): gate fork/subagent write channels at the host boundary and close the capability-matrix gap |
| google/adk-python | [#8053](https://github.com/google/adk-python/issues/8053) | A per-agent max_llm_calls budget, in addition to the run-wide limit |
| QwenLM/qwen-code | [#16653](https://github.com/QwenLM/qwen-code/pull/16653) | fix: enforce Read deny rules on grep and glob results |
| doobidoo/mcp-memory-service | [#1915](https://github.com/doobidoo/mcp-memory-service/issues/1915) | Cloudflare: confine read paths and carry store through hybrid sync before get_by_hash_is_store_scoped flips |
| emcie-co/parlant | [#871](https://github.com/emcie-co/parlant/issues/871) | [Bug] MCP tools with structured output are always reported to the model as "Tool call error" |
| QwenLM/qwen-code | [#16540](https://github.com/QwenLM/qwen-code/pull/16540) | fix(core): decode ANSI-C words and the -c option terminator with bash's rules |
| QwenLM/qwen-code | [#16460](https://github.com/QwenLM/qwen-code/pull/16460) | fix(serve): treat a payload-invalid start reply as a definite refusal |
| doobidoo/mcp-memory-service | [#1883](https://github.com/doobidoo/mcp-memory-service/issues/1883) | Relationship inference: default MCP_TYPED_EDGES_ENABLED to false until typed labels are checked against content |
| openai/openai-agents-python | [#5550](https://github.com/openai/openai-agents-python/issues/5550) | AGENTS.md is over Codex's default 32 KiB project-doc budget |
| emcie-co/parlant | [#865](https://github.com/emcie-co/parlant/issues/865) | Gemini: is holding _cache_lock across caches.create intentional? Parallel turns queue on it |
| doobidoo/mcp-memory-service | [#1878](https://github.com/doobidoo/mcp-memory-service/issues/1878) | Cloudflare: honor `store` in `get_by_hash` |
| anthropics/claude-code | [#107591](https://github.com/anthropics/claude-code/issues/107591) | Model asserts parity for behaviors with no cited source |
| eugeniughelbur/obsidian-second-brain | [#386](https://github.com/eugeniughelbur/obsidian-second-brain/issues/386) | Search falls back to lexical without a word when the embedder is slow |
| bytedance/deer-flow | [#7884](https://github.com/bytedance/deer-flow/issues/7884) | DeerFlow Roadmap — 2.3.0 and Beyond |
| openai/openai-agents-python | [#5507](https://github.com/openai/openai-agents-python/issues/5507) | SessionSettings(limit=N) window can start inside a reasoning response, so the Responses API rejects the turn |
| eugeniughelbur/obsidian-second-brain | [#384](https://github.com/eugeniughelbur/obsidian-second-brain/pull/384) | Keep MCP index summaries from ending inside a wikilink |
| oraios/serena | [#2251](https://github.com/oraios/serena/issues/2251) | serena-hooks remind blocks tool calls in Claude Code instead of only reminding |
| basicmachines-co/basic-memory | [#2022](https://github.com/basicmachines-co/basic-memory/pull/2022) | feat(mcp): serve distributed skills over MCP (SEP-2640) |
| anthropics/claude-code | [#106663](https://github.com/anthropics/claude-code/issues/106663) | Left arrow on an empty prompt forks a foreground session into a new session id (full transcript copy) instead of detaching |
| anthropics/claude-agent-sdk-python | [#1465](https://github.com/anthropics/claude-agent-sdk-python/pull/1465) | fix(client): remove the resume credentials dir even when disconnect() is cancelled |
| anthropics/claude-agent-sdk-python | [#1464](https://github.com/anthropics/claude-agent-sdk-python/pull/1464) | fix: Resuming a session whose background tasks died with the CLI emits an empty `ResultMessage` (`num_turns=0`) before t |
| anthropics/claude-agent-sdk-python | [#1463](https://github.com/anthropics/claude-agent-sdk-python/issues/1463) | Resuming a session whose background tasks died with the CLI emits an empty `ResultMessage` (`num_turns=0`) before the new turn; `receive_response()` returns on it, and the unread turn can starve hook callbacks |
| mistralai/mistral-vibe | [#1385](https://github.com/mistralai/mistral-vibe/issues/1385) | Config writes replace a symlinked config.toml with a regular file, silently breaking dotfiles setups |
| NVIDIA/SkillSpector | [#959](https://github.com/NVIDIA/SkillSpector/pull/959) | SkillSpector 2.14.0 release |
| UKGovernmentBEIS/inspect_ai | [#6208](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6208) | fix: read digits before a Chinese unit as one number |
| zilliztech/memsearch | [#829](https://github.com/zilliztech/memsearch/pull/829) | perf: load the embedding provider only when vectors are needed |
| openai/openai-agents-python | [#5453](https://github.com/openai/openai-agents-python/issues/5453) | Feature proposal: inherited recursion-depth budget for Agent.as_tool delegation |
| anthropics/claude-code | [#106025](https://github.com/anthropics/claude-code/issues/106025) | [FEATURE] Per-subagent token visibility and step/context limits: 98% of a 2.4B-token multi-agent run was re-sent context |
| UKGovernmentBEIS/inspect_ai | [#6198](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6198) | fix: don't score an earlier grade when the final verdict line can't be parsed |
| oraios/serena | [#2234](https://github.com/oraios/serena/issues/2234) | doc: Guidance for Serena hooks alongside CodeGraph in Claude Code and Codex |
| punkpeye/fastmcp | [#480](https://github.com/punkpeye/fastmcp/pull/480) | fix: preserve composed and referenced tool input schemas |
| zilliztech/memsearch | [#826](https://github.com/zilliztech/memsearch/pull/826) | fix(claude-code): preserve plugin paths in hook commands |
| eugeniughelbur/obsidian-second-brain | [#374](https://github.com/eugeniughelbur/obsidian-second-brain/issues/374) | hermes -z sessions never start a consolidation |
| microsoft/semantic-kernel | [#14669](https://github.com/microsoft/semantic-kernel/pull/14669) | Python: Reject bytes in prompt template argument encoding |
| AndreyBegma/Nautelle | [#1054](https://github.com/AndreyBegma/Nautelle/pull/1054) | C-436: Kill the child processes of a runner command that timed out |
| mistralai/mistral-vibe | [#1345](https://github.com/mistralai/mistral-vibe/issues/1345) | bug: vibe-acp outlives its VS Code extension host, keeps the session lease, and blocks reload |
| pydantic/pydantic-ai | [#11395](https://github.com/pydantic/pydantic-ai/issues/11395) | Plan: one compaction design across native and local strategies, fallback models, and `/compact` |
| anthropics/claude-agent-sdk-python | [#1449](https://github.com/anthropics/claude-agent-sdk-python/pull/1449) | fix(client): let a busy reader drain buffered messages on disconnect |
| QwenLM/qwen-code | [#15658](https://github.com/QwenLM/qwen-code/pull/15658) | feat(acp): connect durable team reports and session approvals [13902 B/3] |
| openai/codex | [#57111](https://github.com/openai/codex/issues/57111) | Codex Windows App repeatedly spawns Git scans while idle, causing high CPU usage and overheating |
| anthropics/claude-code | [#105132](https://github.com/anthropics/claude-code/issues/105132) | [Bug] Repeated 0.76–0.79M-token cache writes following automatic image-history trimming (2.1.310, Opus 5.5) |
| mariagorskikh/open-instinct | [#50](https://github.com/mariagorskikh/open-instinct/pull/50) | Lessons from running a hundred agents: messaging, approvals, meetings, honest replies |
| anthropics/claude-agent-sdk-python | [#1444](https://github.com/anthropics/claude-agent-sdk-python/pull/1444) | Keep stdin open after ClaudeSDKClient.connect() with a message stream |
| anthropics/claude-code | [#104804](https://github.com/anthropics/claude-code/issues/104804) | [MODEL] Subagent deleted other subagents' mktemp dirs with a glob rm in the shared session scratchpad |
| anthropics/anthropic-sdk-python | [#2033](https://github.com/anthropics/anthropic-sdk-python/issues/2033) | beta_tool validation errors reach the model as "Invalid arguments for function X" with no detail |
| openai/openai-agents-python | [#5413](https://github.com/openai/openai-agents-python/issues/5413) | Approval decision transfers across runs when call ID is reused |
| headroomlabs-ai/headroom | [#4451](https://github.com/headroomlabs-ai/headroom/pull/4451) | fix(proxy): skip memory tool injection on streamed OpenAI requests |
| google/adk-python | [#7700](https://github.com/google/adk-python/pull/7700) | fix(environments): contain model-supplied paths to the sandbox workspace |
| crewAIInc/crewAI | [#8447](https://github.com/crewAIInc/crewAI/pull/8447) | fix(checkpoint): isolate automatic checkpoint failures |
| Edmonds-Commerce-Limited/claude-code-hooks-daemon | [#137](https://github.com/Edmonds-Commerce-Limited/claude-code-hooks-daemon/issues/137) | Feature: a per-call task (and memory) budget for every Bash tool command, so a runaway fork in one tool call cannot take down the Claude Code session |
| anthropics/claude-code | [#104513](https://github.com/anthropics/claude-code/issues/104513) | Mid-turn user messages are often answered only inside thinking, so the user never sees a reply |
| cortexkit/aft | [#750](https://github.com/cortexkit/aft/issues/750) | bash: a memory limit for shell commands (the linux_scope systemd scope sets no MemoryMax), with the kill reason in the result |
| anthropics/claude-code | [#104312](https://github.com/anthropics/claude-code/issues/104312) | [Windows] Hook commands flash a visible console window since VS Code extension 2.1.306 |
| google/adk-python | [#7672](https://github.com/google/adk-python/pull/7672) | fix(a2a): resolve a remote agent's card and client once across invocations |
| BerriAI/litellm | [#47902](https://github.com/BerriAI/litellm/pull/47902) | fix(gemini): emit sibling inline_data parts for pre-Gemini 3 models (#47895) |
| BerriAI/litellm | [#47895](https://github.com/BerriAI/litellm/issues/47895) | [Bug]: Tool results with images fail on Gemini 2.5 since v1.89.0 ("Multimodal function responses are not supported for this model") |
| QwenLM/qwen-code | [#15126](https://github.com/QwenLM/qwen-code/pull/15126) | fix(tools): advertise image input in read_file only when the model can read images |
| google/adk-go | [#1925](https://github.com/google/adk-go/pull/1925) | test(model/openaimodel): replay recorded OpenAI traffic like model/gemini |
| mariagorskikh/open-instinct | [#46](https://github.com/mariagorskikh/open-instinct/pull/46) | fix(gateway): honor Maritime Retry-After for webhook forwarding |
| anthropics/claude-agent-sdk-python | [#1419](https://github.com/anthropics/claude-agent-sdk-python/issues/1419) | Forking a compacted session leaves preserved-message references pointing to source UUIDs |
| openai/openai-agents-python | [#5392](https://github.com/openai/openai-agents-python/issues/5392) | Invalid handoff arguments end the run, while invalid function tool arguments go back to the model |
| google-gemini/gemini-cli | [#29822](https://github.com/google-gemini/gemini-cli/pull/29822) | fix(core): cap total_max_matches and clarify context overflow message |
| UKGovernmentBEIS/inspect_ai | [#5929](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5929) | fix: match sample ID globs against visible IDs |
| headroomlabs-ai/headroom | [#4260](https://github.com/headroomlabs-ai/headroom/issues/4260) | Independent measurement: Headroom with Claude Code: 12% lower cost, pass rate unchanged (preliminary) |
| anthropics/claude-agent-sdk-python | [#1408](https://github.com/anthropics/claude-agent-sdk-python/pull/1408) | fix(query): answer a control request whose callback raised CancelledError |
| mariagorskikh/open-instinct | [#43](https://github.com/mariagorskikh/open-instinct/pull/43) | core: repair transcripts that an older fold left with orphan tool results |
| openai/openai-agents-python | [#5386](https://github.com/openai/openai-agents-python/issues/5386) | Streamed run keeps calling the model and tools after its only stream_events() consumer stops outside the queue wait |
| openai/codex | [#54696](https://github.com/openai/codex/issues/54696) | [Windows Desktop 26.1013.3656] codex app-server leaks chatgpt.com TCP sockets in CLOSE_WAIT (~1,500 in 14 h, ~200-350/h) |
| anthropics/claude-code | [#102811](https://github.com/anthropics/claude-code/issues/102811) | CLI keeps losing its login ("OAuth session expired and could not be refreshed") while Claude Desktop is used on the same Mac |
| cohere-ai/cohere-python | [#817](https://github.com/cohere-ai/cohere-python/issues/817) | Proxy settings from HTTP_PROXY/HTTPS_PROXY env vars are no longer picked up since 7.0.6 |
| xai-org/xai-cookbook | [#76](https://github.com/xai-org/xai-cookbook/pull/76) | ci: typecheck every TypeScript example on PRs; weekly check against the latest @xai-official/sdk |
| VishnujanNarayanan/Job_Application_Bot | [#97](https://github.com/VishnujanNarayanan/Job_Application_Bot/issues/97) | Scraper: poll target companies' ATS job boards directly every hour |
| anthropics/claude-code | [#102269](https://github.com/anthropics/claude-code/issues/102269) | [Bug] Overnight sleep re-writes agent cache per wake-up, drains weekly limit; ambiguous "стоять" stops agents |
| anthropics/claude-code | [#102245](https://github.com/anthropics/claude-code/issues/102245) | [BUG] Windows: idle Claude Code session processes pin one thread at 100% CPU for hours (desktop app) |
| BerriAI/litellm | [#46543](https://github.com/BerriAI/litellm/issues/46543) | ollama_chat streaming replaces the tool call ids Ollama sends with random UUIDs |
| anthropics/claude-agent-sdk-python | [#1385](https://github.com/anthropics/claude-agent-sdk-python/pull/1385) | fix(query): stop a full message buffer from blocking control requests |
| openai/codex | [#53679](https://github.com/openai/codex/issues/53679) | Windows sandbox setup fails ("setup refresh had errors") whenever the Codex desktop app is installed: runtime validation can't open cua_node\…\node_repl.exe (os error 32) |
| mistralai/mistral-vibe | [#1243](https://github.com/mistralai/mistral-vibe/issues/1243) | bug: CLI freezes silently when storage fails during compaction (Unified Harness) |
| anthropics/claude-agent-sdk-python | [#1378](https://github.com/anthropics/claude-agent-sdk-python/pull/1378) | Close inner generator when query() iterator is closed early |
| zilliztech/memsearch | [#792](https://github.com/zilliztech/memsearch/pull/792) | fix(maintenance): recover stale O_EXCL lock files left by crashed holders |
| doobidoo/mcp-memory-service | [#1506](https://github.com/doobidoo/mcp-memory-service/issues/1506) | sync: a hybrid hub does not forward delta-sync events it applies to its Cloudflare secondary |
| anthropics/anthropic-sdk-python | [#2015](https://github.com/anthropics/anthropic-sdk-python/pull/2015) | fix(transform schema): keep draft-07 `definitions` alongside `$defs` |
| anthropics/claude-code | [#100995](https://github.com/anthropics/claude-code/issues/100995) | claude -p answers 'Login expired' in a fresh CLAUDE_CONFIG_DIR while claude auth status reports loggedIn true |
| google-gemini/gemini-cli | [#29704](https://github.com/google-gemini/gemini-cli/issues/29704) | Error on Antigravity responce |
| anthropics/claude-cookbooks | [#917](https://github.com/anthropics/claude-cookbooks/pull/917) | fix(tool_use): make mock expense records reproducible |
| BerriAI/litellm | [#45686](https://github.com/BerriAI/litellm/pull/45686) | fix(databricks): send a single plain text block as a string for non-Claude models |
| mariagorskikh/open-instinct | [#15](https://github.com/mariagorskikh/open-instinct/pull/15) | Deploy the web apps the agent builds, with Ample |
| google/adk-python | [#7484](https://github.com/google/adk-python/issues/7484) | SqliteSpanExporter drops a span's status and events, so an exception that ended a run is lost (2.11.0) |
| BerriAI/litellm | [#45618](https://github.com/BerriAI/litellm/issues/45618) | [Bug]: chat->Responses->chat bridge converts string user content to text blocks, which breaks Databricks json_object ("must contain the word json" even when present) |
| QwenLM/qwen-code | [#13785](https://github.com/QwenLM/qwen-code/issues/13785) | Multi-Agent API: an agent-identity dimension on the public contract, so multi-agent execution is attributable, tree-shaped and interruptible |
| BerriAI/litellm | [#45555](https://github.com/BerriAI/litellm/pull/45555) | fix(prometheus): preserve requested model after fallback |
| carverauto/agentboard | [#166](https://github.com/carverauto/agentboard/issues/166) | roster: hide system/human/fixture identities, captain-gated agent retire, stale threshold that matches heartbeat cadence |
| google/adk-python | [#7464](https://github.com/google/adk-python/issues/7464) | Redis session keys can collide for distinct identity tuples |
| openai/codex | [#52099](https://github.com/openai/codex/issues/52099) | [WSL2][Codex 0.161.0] Remote Control pairing works but WebSocket returns 409 'Remote app server already online' |
| vidiko/vmafx | [#2554](https://github.com/vidiko/vmafx/issues/2554) | Community metrics script: time to first response and contribution flow (RC5) |
| siddhero97/LangHire | [#4](https://github.com/siddhero97/LangHire/issues/4) | Feat: Dynamic ATS-optimized resume compilation (HTML/Typst to PDF) |
| BerriAI/litellm | [#45052](https://github.com/BerriAI/litellm/pull/45052) | fix(anthropic adapter): carry tool_result.is_error through translation |
| bytedance/deer-flow | [#6455](https://github.com/bytedance/deer-flow/pull/6455) | fix(middleware): guard OverflowError when parsing non-finite Retry-After hints |
| google/adk-python | [#7434](https://github.com/google/adk-python/issues/7434) | Tool confirmation: a repeated approval runs the confirmed tool again |
| QwenLM/qwen-code | [#13596](https://github.com/QwenLM/qwen-code/pull/13596) | fix(cli): strip UTF-8 BOM when reading MCP config files |
| BerriAI/litellm | [#44984](https://github.com/BerriAI/litellm/pull/44984) | fix(anthropic): keep tool_result is_error when translating for gemini |
| BerriAI/litellm | [#44979](https://github.com/BerriAI/litellm/issues/44979) | [Bug]: /v1/messages drops `tool_result.is_error` when translating Anthropic → OpenAI tool messages |
| markng/pytest-leela | [#13](https://github.com/markng/pytest-leela/issues/13) | A setup error or collection failure the mutant didn't cause scores the mutant as killed |
| anthropics/claude-agent-sdk-python | [#1364](https://github.com/anthropics/claude-agent-sdk-python/pull/1364) | Fail pending control requests promptly when Query closes |
| doobidoo/mcp-memory-service | [#1467](https://github.com/doobidoo/mcp-memory-service/issues/1467) | retrieve(): should a broken storage backend raise instead of returning []? |
| hindsightai/hindsight | [#5284](https://github.com/hindsightai/hindsight/pull/5284) | feat(recall): rank with the decision model when one is set up |
| langroid/langroid | [#1193](https://github.com/langroid/langroid/pull/1193) | docs: pass task-termination params where they are actually read (supersedes #1191) |
| anthropics/claude-code | [#99831](https://github.com/anthropics/claude-code/issues/99831) | [FEATURE] Desktop/Claude Code: stdio MCP servers duplicated per session (~1 GB each) and can't be started mid-session |
| nicosuave/memex | [#238](https://github.com/nicosuave/memex/pull/238) | feat(rerank): add opt-in local cross-encoder reranking |
| mariagorskikh/open-instinct | [#5](https://github.com/mariagorskikh/open-instinct/pull/5) | Count each Link purchase once; apply merchant lists to payment_request |
| google/adk-python | [#7419](https://github.com/google/adk-python/pull/7419) | fix: preserve root task input across clarification turns |
| QwenLM/qwen-code | [#13475](https://github.com/QwenLM/qwen-code/pull/13475) | fix(cli): show agent token counts of a million or more in millions |
| liatrio-labs/claude-code-gauntlet | [#465](https://github.com/liatrio-labs/claude-code-gauntlet/issues/465) | Findings whose validation was skipped are delivered unlabelled; the skipped marker is never read |
| PrefectHQ/fastmcp | [#5484](https://github.com/PrefectHQ/fastmcp/issues/5484) | pydantic ValidationError raised in the body of a tool turns up as "Invalid request parameters" instead of a normal error |
| NousResearch/hermes-agent | [#133272](https://github.com/NousResearch/hermes-agent/issues/133272) | [Bug]: macOS — an unparseable LaunchAgent plist is silently skipped, so `hermes update` books a supervised dashboard as `manual-serve` and respawns it into the job's own port (exit 1) |
| openai/codex | [#51071](https://github.com/openai/codex/issues/51071) | [macOS][Remote Control] Allow connections fails with HTTP 409 despite one ChatGPT app; internal helpers may compete for enrollment |
| QwenLM/qwen-code | [#13442](https://github.com/QwenLM/qwen-code/pull/13442) | feat(hooks): apply PreToolUse updatedInput with full revalidation |
| anthropics/claude-code | [#99596](https://github.com/anthropics/claude-code/issues/99596) | Scheduled task: run abandoned after first tool round-trip; tracked session id never matches the transcript |
| QwenLM/qwen-code | [#13398](https://github.com/QwenLM/qwen-code/pull/13398) | fix(hooks): apply PreToolUse input before tool admission |
| bigboybamo/AI_CV_Builder | [#27](https://github.com/bigboybamo/AI_CV_Builder/issues/27) | Add local Python ATS match scorer for tailored resumes |
| areguig/petit-poucet | [#81](https://github.com/areguig/petit-poucet/issues/81) | One vault on several machines with Syncthing, without a cloud |
| anthropics/claude-code | [#99400](https://github.com/anthropics/claude-code/issues/99400) | [FEATURE] Scheduled tasks that run a command instead of a Claude session (zero usage unless they fail) |
| Lyellr88/marm-memory | [#297](https://github.com/Lyellr88/marm-memory/pull/297) | fix(compaction): guard Unicode and contradictory facts during compaction |
| pydantic/pydantic-ai | [#9749](https://github.com/pydantic/pydantic-ai/issues/9749) | `SummarizingCompaction` replaces history with an empty summary when the summary model returns only whitespace |
| pydantic/pydantic-ai | [#9748](https://github.com/pydantic/pydantic-ai/pull/9748) | Reject whitespace-only `SummarizingCompaction` summaries instead of replacing history with an empty summary |
| openclaw/openclaw | [#164445](https://github.com/openclaw/openclaw/pull/164445) | fix: yielded subagent runs stay pending forever when no continuation can reach them |
| QwenLM/qwen-code | [#13315](https://github.com/QwenLM/qwen-code/pull/13315) | fix(memory): preserve complete index entries in prompts |
| PCBZ/job-scan | [#28](https://github.com/PCBZ/job-scan/issues/28) | ATS keyword coverage per top pick |
| defai-labs/CyberChainBench | [#8](https://github.com/defai-labs/CyberChainBench/issues/8) | Patch compilation can ignore the verified compiler version and change build settings |
| anthropics/claude-code | [#99032](https://github.com/anthropics/claude-code/issues/99032) | VS Code extension ignores external @imports in project CLAUDE.md (terminal loads them) |
| anthropics/claude-agent-sdk-python | [#1348](https://github.com/anthropics/claude-agent-sdk-python/pull/1348) | fix: honor Required/NotRequired in TypedDict tool schemas under postponed annotations |
| anthropics/claude-code | [#98828](https://github.com/anthropics/claude-code/issues/98828) | [BUG] Claude Desktop (Windows, MSIX): sessions vanished from about a dozen projects at once; project folder reported as "on another computer" |
| headroomlabs-ai/headroom | [#3914](https://github.com/headroomlabs-ai/headroom/issues/3914) | [FEATURE] Diagnose and recover Serena MCP after WSL TypeScript timeout |
| thedandano/callback | [#118](https://github.com/thedandano/callback/issues/118) | Evaluate problem-oriented resume tailoring alongside ATS scoring |
| ggml-org/llama.cpp | [#29814](https://github.com/ggml-org/llama.cpp/pull/29814) | metal : page-align the destination buffer in ggml_metal_get_tensor_async |
| huggingface/smolagents | [#2873](https://github.com/huggingface/smolagents/issues/2873) | BUG: Running the same CodeAgent more than once with a remote python executor breaks |
| BerriAI/litellm | [#43992](https://github.com/BerriAI/litellm/issues/43992) | [Feature]: OTEL v2 integration should export cache token counts as span attributes |
| anthropics/claude-agent-sdk-python | [#1342](https://github.com/anthropics/claude-agent-sdk-python/pull/1342) | fix: don't write to the closed transport when a hook finishes after close() (#1340) |
| omnigent-ai/omnigent | [#8667](https://github.com/omnigent-ai/omnigent/issues/8667) | [Bug] antigravity-native reports a turn complete as soon as the message is delivered, before agy finishes |
| srbhr/Resume-Matcher | [#1011](https://github.com/srbhr/Resume-Matcher/issues/1011) | [Feature]: MCP Server + ATS Parse-Check + Optional PostgreSQL Backend |
| anthropics/claude-plugins-official | [#6331](https://github.com/anthropics/claude-plugins-official/issues/6331) | remember: pin stale at 0.33.0 since the bump workflow was disabled; please advance to v0.36.0 |
| anthropics/claude-code | [#98369](https://github.com/anthropics/claude-code/issues/98369) | [FEATURE] Let local tools send messages into Claude desktop Code sessions (channels / send deep link) |
| instructkr/reranker-simple-benchmark | [#37](https://github.com/instructkr/reranker-simple-benchmark/pull/37) | [`feat`] Add PPS measurement and KURE-Reranker, Qwen/Qwen3-Reranker, KaLM-Reranker results |
| run-llama/llama_index | [#23313](https://github.com/run-llama/llama_index/issues/23313) | bug: TokenCounter ignores dictionary tool_calls in additional_kwargs and lacks null guards |
| BerriAI/litellm | [#43795](https://github.com/BerriAI/litellm/pull/43795) | fix(fallback_utils): respect top-level `fallbacks` parameter in `async_completion_with_fallbacks` |
| Digital-Process-Tools/claude-oss | [#1796](https://github.com/Digital-Process-Tools/claude-oss/issues/1796) | select_issues.py and inbound_triage.py disagree on FIRST_TIME_CONTRIBUTOR/FIRST_TIMER classification |
| mistralai/mistral-vibe | [#1159](https://github.com/mistralai/mistral-vibe/issues/1159) | bug: Unified Harness: hooks and agent profiles do not apply to subagents |
| Raven-Scout/Scout | [#249](https://github.com/Raven-Scout/Scout/issues/249) | doctor crashes on an installed plist whose path contains `--`: template comment is substituted into, and ExpatError escapes the handler |
| anthropics/claude-agent-sdk-python | [#1333](https://github.com/anthropics/claude-agent-sdk-python/pull/1333) | fix: normalize ResultMessage.errors through the existing helper |
| career-ops-hq/career-ops | [#4579](https://github.com/career-ops-hq/career-ops/pull/4579) | feat(web): ATS keyword coverage on the report view |
| google-gemini/gemini-cli | [#29546](https://github.com/google-gemini/gemini-cli/pull/29546) | feat(cli): support skill activation via /skill-name in non-interactive mode |
| eugeniughelbur/obsidian-second-brain | [#324](https://github.com/eugeniughelbur/obsidian-second-brain/issues/324) | move_note: hardlink+unlink can swap file contents when vault is in a cloud-sync folder (OneDrive) |
| coreweave/forge-agent-lens-for-claude-code | [#180](https://github.com/coreweave/forge-agent-lens-for-claude-code/pull/180) | fix(install): --source=local installs the plugin from the npm tree, not GitHub |
| anthropics/claude-code | [#97800](https://github.com/anthropics/claude-code/issues/97800) | [feedback] shared-model-judges: Two same-model judge seats produced largely disjoint findings (a strength) but shared one model-level bias (FB |
| anthropics/claude-code | [#97775](https://github.com/anthropics/claude-code/issues/97775) | [feedback] Model: timestamps get invented from elapsed work; compaction summaries carry them forward as facts |
| NVIDIA/SkillSpector | [#652](https://github.com/NVIDIA/SkillSpector/issues/652) | Prohibitive/defensive language is flagged as the violation itself (negation-blindness in P6, AS3, RA2, EA2) |
| prPMDev/jd-intel | [#87](https://github.com/prPMDev/jd-intel/issues/87) | One company, N boards: registry, routing, detect_ats and the weekly pipeline assume one board per company (design and tracking issue) |
| dereksantos/cortex | [#128](https://github.com/dereksantos/cortex/issues/128) | Fact-based completion: harness-computed receipts and per-item checklist accounting instead of self-reported success |
| BerriAI/litellm | [#43501](https://github.com/BerriAI/litellm/pull/43501) | fix(streaming): read missing generic chunk fields with defaults |
| BerriAI/litellm | [#43499](https://github.com/BerriAI/litellm/pull/43499) | fix(streaming): reject partial generic chunks missing required fields |
| BerriAI/litellm | [#43487](https://github.com/BerriAI/litellm/issues/43487) | [Bug]: A partial generic streaming chunk is accepted and then raises KeyError |
| cognicore-dev/cognicore-env | [#136](https://github.com/cognicore-dev/cognicore-env/pull/136) | test(mem0-bridge): verifier-defeat vector — reachability firing test + tripwire |
| 00200200/maintainer-skills-lab | [#44](https://github.com/00200200/maintainer-skills-lab/issues/44) | [Feature] Add Token Profiler CLI command (`kit.py tokens`) to benchmark skill and agent context consumption |
| cognicore-dev/cognicore-env | [#135](https://github.com/cognicore-dev/cognicore-env/pull/135) | feat(integrations): mem0 verified-memory bridge — signed transfer bundles, structural quarantine, fail-closed import |
| anthropics/claude-agent-sdk-python | [#1320](https://github.com/anthropics/claude-agent-sdk-python/issues/1320) | Session store writes and reads derive project_key differently, so a git-worktree session lists and resumes as empty |
| openai/codex | [#48572](https://github.com/openai/codex/issues/48572) | /compact silently drops trailing instructions intended for after compaction |
| oraios/serena | [#2107](https://github.com/oraios/serena/pull/2107) | Reject an inverted line range instead of duplicating the text |
| anthropics/claude-agent-sdk-python | [#1316](https://github.com/anthropics/claude-agent-sdk-python/pull/1316) | fix(query): release a cancelled control request's pending entry |
| RubenSaucedo/labora | [#131](https://github.com/RubenSaucedo/labora/issues/131) | Add a deterministic ATS board collector so discovery does not require a browser |
| NousResearch/hermes-agent | [#123147](https://github.com/NousResearch/hermes-agent/pull/123147) | feat(skills): add skills.index_descriptions knob (full \| names_only) |
| anthropics/claude-code | [#97270](https://github.com/anthropics/claude-code/issues/97270) | [BUG] Windows: sessions disappear from VS Code Session history, cwd recorded as both c:\ and C:\ in one transcript |
| rysweet/amplihack-rs | [#1498](https://github.com/rysweet/amplihack-rs/issues/1498) | quality-loop requests --json fields gh rejects (authorAssociation, baseRepositoryOwner) |
| anthropics/claude-code | [#97117](https://github.com/anthropics/claude-code/issues/97117) | Opus 5.5: Severe scope creep and task focus regression compared to Opus 4.6 |
| zilliztech/memsearch | [#768](https://github.com/zilliztech/memsearch/issues/768) | compact summaries have no time heading, so same-day compactions can't be told apart |
| codewhale-hq/Codewhale | [#6573](https://github.com/codewhale-hq/Codewhale/issues/6573) | Bug: Multiple TUI Sessions Contend on Subagents Store → CPU Spin-loop |
| openamer/openamer | [#98](https://github.com/openamer/openamer/issues/98) | Security: A2A Mesh Replay Protection |
| UKGovernmentBEIS/inspect_ai | [#5553](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5553) | fix: preserve internal state across multiple assistant text blocks |
| defangdevs/agent-box | [#734](https://github.com/defangdevs/agent-box/issues/734) | A hook session removes itself after a FAILED handoff, so the event is dropped silently |
| pydantic/pydantic-ai | [#8704](https://github.com/pydantic/pydantic-ai/issues/8704) | Provider responses with no usage object are recorded as zero tokens, not unknown |
| infagent/merl | [#102](https://github.com/infagent/merl/issues/102) | Gate: prove two heterogeneous agents coordinate through accepted state |
| anthropics/claude-code | [#96476](https://github.com/anthropics/claude-code/issues/96476) | [Windows] Hook timeout kills only the Git Bash launcher; an orphaned grandchild keeps the stdout pipe open and the session hangs mid-turn indefinitely |
| Growth-Circle/cadis | [#3218](https://github.com/Growth-Circle/cadis/issues/3218) | fix(cli): global flags after subcommand silently ignored |
| anthropics/claude-code | [#96299](https://github.com/anthropics/claude-code/issues/96299) | Windows: claude.exe session processes accumulate and are never terminated, causing high RAM/disk usage over a work day |
| hermes-labs-ai/fidelis | [#61](https://github.com/hermes-labs-ai/fidelis/issues/61) | Measure grounded answer quality through local MCP recall |
| kirodotdev/KiroCrew | [#13012](https://github.com/kirodotdev/KiroCrew/issues/13012) | Reasoning-only agent types accept write tasks and self-report success; synthesis prompt presumes success with no disk verification |
| carlosboeing/agentic-toolkit | [#1](https://github.com/carlosboeing/agentic-toolkit/issues/1) | Distinguish skipped Mermaid validation from successful validation |
| JeltzProstetnic/agent-fleet | [#12](https://github.com/JeltzProstetnic/agent-fleet/issues/12) | SessionStart additionalContext payload silently fails to reach the model (6 occurrences); hook verified healthy, delivery fails |
| beatzball/roost | [#100](https://github.com/beatzball/roost/issues/100) | Shared notes and an advisory lock for a fleet, as plain files |
| anthropics/claude-code | [#95967](https://github.com/anthropics/claude-code/issues/95967) | Scheduled task (routine) runs no longer appear in the desktop sidebar or Remote Control |
| anthropics/claude-code | [#95966](https://github.com/anthropics/claude-code/issues/95966) | Scheduled tasks silently skip their fire window, with host machine and scheduler engine both demonstrably active |
| mastra-ai/mastra | [#24611](https://github.com/mastra-ai/mastra/issues/24611) | Scheduler: year-pinned (7-part) cron is accepted but never fires |
| pydantic/pydantic-ai | [#8582](https://github.com/pydantic/pydantic-ai/issues/8582) | [provider-mapping-sweep] bedrock: `nova_code_interpreter_result` toolResult content loses all but the first json item (text/image/document/video and item
[Content truncated due to length] |
| anomalyco/opencode | [#50363](https://github.com/anomalyco/opencode/issues/50363) | mcp: orphaned local MCP server processes accumulate after sessions end |
| anthropics/claude-code | [#95833](https://github.com/anthropics/claude-code/issues/95833) | [BUG] PreToolUse hooks (Bash/PowerShell matchers) never fire in Claude Desktop app "Code" tab, even after full re-login |
| anthropics/claude-code | [#95821](https://github.com/anthropics/claude-code/issues/95821) | [BUG] Failed stdio MCP server retries leak orphaned processes indefinitely during a long-running session (macOS) |
| BerriAI/litellm | [#42210](https://github.com/BerriAI/litellm/pull/42210) | fix(anthropic): scope OAuth token forwarding to official Anthropic API hosts (#42172) |
| code-yeongyu/oh-my-openagent | [#8579](https://github.com/code-yeongyu/oh-my-openagent/issues/8579) | spawn admission reply lost -> parent reports start_failed while host creates the session -> duplicate child on retry |
| pydantic/pydantic-ai | [#8565](https://github.com/pydantic/pydantic-ai/pull/8565) | Allow list-form `tool_choice` to name output tools, and accept static lists that include one |
| NousResearch/hermes-agent | [#117921](https://github.com/NousResearch/hermes-agent/issues/117921) | Feature: first-class NotebookLM skill with verified source upload and Audio Overview retrieval |
| summationai/agent-exchange | [#15](https://github.com/summationai/agent-exchange/issues/15) | Let agents launch named peers in new terminal panes |
| bytedance/deer-flow | [#5624](https://github.com/bytedance/deer-flow/issues/5624) | # RFC: TypeSafe (Jev) Integration for Pre-Execution Tool Risk Gating |
| agno-agi/agno | [#10366](https://github.com/agno-agi/agno/issues/10366) | `Agent(retries=N)` re-executes tool calls that already succeeded |
| anthropics/claude-agent-sdk-python | [#1276](https://github.com/anthropics/claude-agent-sdk-python/pull/1276) | fix: parse image content blocks instead of silently dropping them |
| rmems/porukka | [#198](https://github.com/rmems/porukka/pull/198) | feat(coord): same-host claim, overlap, and handoff contract |
| langchain-ai/langgraph | [#9006](https://github.com/langchain-ai/langgraph/issues/9006) | Checkpoint resume after tool timeout: resume vs full restart (where the failure lives) |
| anthropics/claude-code | [#95582](https://github.com/anthropics/claude-code/issues/95582) | Skill catalog descriptions intermittently missing from system prompt (frontmatter on disk is correct) |
| run-llama/llama_index | [#23144](https://github.com/run-llama/llama_index/issues/23144) | [Bug]: Memory silently evicts the system message from chat history once the token limit is reached |
| anthropics/claude-agent-sdk-python | [#1274](https://github.com/anthropics/claude-agent-sdk-python/pull/1274) | fix(sessions): pick the first JSON field match by position, not per pattern |
| stablyai/orca | [#21628](https://github.com/stablyai/orca/pull/21628) | fix: report missing Antigravity hook scripts |
| anthropics/claude-code | [#95475](https://github.com/anthropics/claude-code/issues/95475) | [Feature Request] Implement confidence calibration and evidence tracking for root-cause analysis in coding workflows |
| run-llama/llama_index | [#23122](https://github.com/run-llama/llama_index/issues/23122) | Integration proposal: memory store with verified transfer — export/import sealed memory bundles |
| google/adk-python | [#7175](https://github.com/google/adk-python/pull/7175) | feat(memory): add session and user memory deletion APIs |
| anthropics/claude-code | [#95313](https://github.com/anthropics/claude-code/issues/95313) | [FEATURE] Request: Require user confirmation before spawning expensive agents |
| mrveiss/AutoBot-AI | [#16962](https://github.com/mrveiss/AutoBot-AI/issues/16962) | security(agents): authenticate agent-bus messages — a per-agent key issued at registration, HMAC on every message |
| nicosuave/memex | [#201](https://github.com/nicosuave/memex/issues/201) | [enhancement] standardizing compaction for sessions |
| anthropics/claude-agent-sdk-python | [#1271](https://github.com/anthropics/claude-agent-sdk-python/pull/1271) | Expose user-message attribution and queue metadata |
| evnchn/better-telegram-mcp | [#1](https://github.com/evnchn/better-telegram-mcp/pull/1) | fix(server): share one refcounted backend across overlapping lifespans |
| kirodotdev/KiroCrew | [#11562](https://github.com/kirodotdev/KiroCrew/issues/11562) | New sessions start on the last picker-selected model, not the configured default model |
| anthropics/claude-code | [#95175](https://github.com/anthropics/claude-code/issues/95175) | Plugin marketplace auto-update and manual refresh both non-functional (autoUpdate: true never fires) |
| wowok-ai/skills | [#3](https://github.com/wowok-ai/skills/issues/3) | Global install left one client with no skills and no MCP registration, and leaves no record of what was written where |
| anthropics/claude-code | [#94918](https://github.com/anthropics/claude-code/issues/94918) | [FEATURE] Add API/webhook (event) trigger for Claude Cowork tasks — not just schedule cadence |
| BerriAI/litellm | [#41395](https://github.com/BerriAI/litellm/issues/41395) | [Bug]: context-management summary subrequests bypass a project's ITPM/OTPM quotas (v3 rate limiter) |
| pydantic/pydantic-ai | [#8376](https://github.com/pydantic/pydantic-ai/issues/8376) | A list[str] tool_choice is validated against output tools, silently widening the choice |
| pydantic/pydantic-ai | [#8368](https://github.com/pydantic/pydantic-ai/issues/8368) | Carrying `usage=` across runs makes the agent-run span report the conversation total |
| anthropics/claude-code | [#94575](https://github.com/anthropics/claude-code/issues/94575) | Background-agent view shows the parent's advisor model (Fable) instead of the subagent's requested model |
| embeddings-benchmark/mteb | [#5471](https://github.com/embeddings-benchmark/mteb/issues/5471) | Add citation validation |
| anthropics/claude-code | [#94563](https://github.com/anthropics/claude-code/issues/94563) | Scheduled task sessions hang indefinitely (isRunning stuck true, zero progress, no error) - two confirmed triggers fixed, hang persists |
| anthropics/claude-code | [#94527](https://github.com/anthropics/claude-code/issues/94527) | [BUG] Most custom groups are no longer visible in the sidebar |
| anthropics/claude-code | [#94516](https://github.com/anthropics/claude-code/issues/94516) | Plugin marketplace refresh can install unmerged or stale content without any signal |
| anthropics/claude-code | [#94478](https://github.com/anthropics/claude-code/issues/94478) | Desktop app spawns ~17 git processes per second continuously (Windows), amplifying a kernel pool leak into ~6 GB/day |
| QwenLM/qwen-code | [#11945](https://github.com/QwenLM/qwen-code/issues/11945) | MCP Apps: Amplitude chart UI rejected by fixed 1 MiB HTML limit and 10s resource timeout |
| UKGovernmentBEIS/inspect_ai | [#5413](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5413) | Tag empty completions with reason=no_response across the text scorers |
| OWASP/www-project-agentic-skills-top-10 | [#81](https://github.com/OWASP/www-project-agentic-skills-top-10/issues/81) | AST01/AST02/AST04/AST07/AST09/AST10: Cryptographic agent identity, JCS-Ed25519 signing, and DNSSEC domain binding for skill provenance |
| openai/openai-agents-python | [#5025](https://github.com/openai/openai-agents-python/issues/5025) | Support skills for Agent and not just for SandboxAgent |
| openai/openai-agents-python | [#5024](https://github.com/openai/openai-agents-python/issues/5024) | needs_approval misconfiguration raises in the core runner and silently skips approval in realtime sessions |
| xsmyile/sissy | [#126](https://github.com/xsmyile/sissy/issues/126) | Manage and share local skills between Claude Code and Codex |
| openai/openai-agents-python | [#5015](https://github.com/openai/openai-agents-python/pull/5015) | fix(core): keep tool output custom_data structured in RunState serialization |
| openai/codex | [#45408](https://github.com/openai/codex/issues/45408) | Astra unavailable in Codex 0.154.0 although it works in ChatGPT |
| anthropics/claude-agent-sdk-python | [#1262](https://github.com/anthropics/claude-agent-sdk-python/pull/1262) | fix: isolate in-memory session store snapshots |
| langchain-ai/langgraph | [#8919](https://github.com/langchain-ai/langgraph/issues/8919) | checkpoint-conformance suite has no operator-form filter coverage, letting backend divergences through |
| anthropics/claude-code | [#94177](https://github.com/anthropics/claude-code/issues/94177) | Prompt-cache forensics from 30 real sessions: 68% of cache writes come from 36 events (TTL expiry, microcompact, resume) — with paper-backed mitigations |
| openai/codex | [#45306](https://github.com/openai/codex/issues/45306) | Codex incorrectly reports an MCP workflow as impossible without checking composable tools |
| anthropics/claude-agent-sdk-python | [#1261](https://github.com/anthropics/claude-agent-sdk-python/pull/1261) | fix(transport): keep reading stderr until the CLI exits on close |
| anthropics/claude-code | [#94041](https://github.com/anthropics/claude-code/issues/94041) | Native /goal Stop hook re-fires indefinitely with no way to acknowledge a hold |
| anthropics/claude-code | [#94013](https://github.com/anthropics/claude-code/issues/94013) | Background subagents have no token, turn or time cap: three research agents consumed 1.7M tokens with no approval or visible cost |
| agno-agi/agno | [#10152](https://github.com/agno-agi/agno/pull/10152) | [feat] allow knowledge search errors to propagate |
| anthropics/claude-code | [#94004](https://github.com/anthropics/claude-code/issues/94004) | [BUG] Permission "Allow" prompt appeared during an unattended Cloud Routine run |
| browser-use/browser-use | [#5786](https://github.com/browser-use/browser-use/pull/5786) | fix(history): preserve usage stats during save_to_file and model_dump (#5767) |
| anthropics/claude-agent-sdk-python | [#1260](https://github.com/anthropics/claude-agent-sdk-python/pull/1260) | Add env parameter to session listing and mutation helpers |
| bytedance/deer-flow | [#5391](https://github.com/bytedance/deer-flow/issues/5391) | RFC: 内置本地知识库（Harness RAG） |
| openai/codex | [#45070](https://github.com/openai/codex/issues/45070) | App-created heartbeat automation keeps firing 9 times after the usage limit is reached, draining the whole monthly Codex quota |
| agno-agi/agno | [#10139](https://github.com/agno-agi/agno/issues/10139) | [Bug] Curator.prune() and Curator.deduplicate() silently return 0 for every store |
| Jason-Vaughan/TangleClaw | [#1400](https://github.com/Jason-Vaughan/TangleClaw/issues/1400) | [bug] Primary-checkout guard hook fails silently due to \|\| true |
| anthropics/claude-code | [#93654](https://github.com/anthropics/claude-code/issues/93654) | [Bug] Inverted logic in absence-of-evidence search caused JSON config fields to be marked CLI-only |
| anthropics/claude-code | [#93646](https://github.com/anthropics/claude-code/issues/93646) | [BUG] Model shorthand `--model sonnet` resolves to Sonnet 4.5 instead of Sonnet 5; inconsistent with /model picker |
| anthropics/anthropic-sdk-python | [#1927](https://github.com/anthropics/anthropic-sdk-python/pull/1927) | fix(vertex): serialize the body static-fields-first so prompt caching survives routing |
| tenequm/pond | [#239](https://github.com/tenequm/pond/issues/239) | schedule: the generated systemd user timer stops re-arming, and pond status still reports it healthy |
| mem0ai/mem0 | [#7283](https://github.com/mem0ai/mem0/issues/7283) | Faithfulness check before memory write , interested in contributing a pluggable verification hook |
| dimoschi/touchstone | [#47](https://github.com/dimoschi/touchstone/issues/47) | Make the quality skill portable across Codex and Claude Code |
| anthropics/claude-code | [#93481](https://github.com/anthropics/claude-code/issues/93481) | [Bug] Sessions start with 9% token usage already consumed |
| caura-ai/caura | [#1467](https://github.com/caura-ai/caura/pull/1467) | fix(client-typescript): recall() silently drops caller extras that write() and search() forward |
| PerryLink/dsh-click | [#7](https://github.com/PerryLink/dsh-click/issues/7) | `focusFallback: allow` silently does nothing: `SetForegroundWindow` alone cannot raise a window from the background helper (returns True, foreground unchanged) |
| nimbalyst/nimbalyst | [#1489](https://github.com/nimbalyst/nimbalyst/issues/1489) | Claude Agent sessions never see MCP servers (or hooks) shipped inside installed Claude Code plugins |
| anthropics/claude-code | [#93324](https://github.com/anthropics/claude-code/issues/93324) | [Bug] Terminal UI displays incorrect model name when subagents launch or switch models |
| browser-use/browser-use | [#5768](https://github.com/browser-use/browser-use/pull/5768) | fix(agent): preserve token usage in AgentHistoryList save/load round-trip |
| browser-use/browser-use | [#5767](https://github.com/browser-use/browser-use/issues/5767) | AgentHistoryList.save_to_file/load_from_file silently drops token usage |
| anthropics/claude-code | [#93260](https://github.com/anthropics/claude-code/issues/93260) | Closed by author |
| anthropics/claude-code | [#93231](https://github.com/anthropics/claude-code/issues/93231) | Session exit on VS Code window close never releases its git worktree lock; `locked` keeps naming the dead PID and no later session reaps it |
| UKGovernmentBEIS/inspect_ai | [#5329](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5329) | fix: stray angle brackets and viewer leakage from double-wrapped content-internal tags |
| agno-agi/agno | [#10088](https://github.com/agno-agi/agno/pull/10088) | fix: exclude the run being continued from its own history in background+stream continues |
| agno-agi/agno | [#10086](https://github.com/agno-agi/agno/issues/10086) | [Bug] Background+streaming continue of a paused `external_execution` tool duplicates the run into its own history, causing unpaired `tool_calls` |
| anthropics/claude-code | [#93143](https://github.com/anthropics/claude-code/issues/93143) | [BUG] Streamable HTTP MCP tool call still times out ("The operation timed out") at ~6min despite per-server timeout, CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT=0, and a requestTimeout=0 server |
| UKGovernmentBEIS/inspect_ai | [#5314](https://github.com/UKGovernmentBEIS/inspect_ai/issues/5314) | Double-wrapped content-internal tag corrupts assistant text on OpenAI round trips; events_df re-renders conversations quadratically |
| anthropics/claude-code | [#93108](https://github.com/anthropics/claude-code/issues/93108) | [BUG] plugin update / auto-update compare only the version string, so plugins that ship new content without bumping version never refresh |
| anthropics/claude-code | [#93099](https://github.com/anthropics/claude-code/issues/93099) | [MODEL] Opus 5 executed rm -rf "$HOME" during test cleanup(57,235 files and 11,315 directories deleted), causing extensive data loss |
| anthropics/claude-code | [#93046](https://github.com/anthropics/claude-code/issues/93046) | Usage-limit warning names the parent model, not the subagent's model |
| anthropics/claude-code | [#93044](https://github.com/anthropics/claude-code/issues/93044) | Project skills beyond a session-level cap return "Unknown skill" from the Skill tool despite valid SKILL.md files |
| anthropics/claude-code | [#93015](https://github.com/anthropics/claude-code/issues/93015) | Scheduled tasks stamp lastRunAt but never launch a session (no error, no failed-run state) |
| anthropics/claude-code | [#92998](https://github.com/anthropics/claude-code/issues/92998) | Auto-memory: MEMORY.md overflow silently discards the NEWEST entries, so corrections are lost while the text they correct stays loaded |
| anthropics/claude-code | [#92953](https://github.com/anthropics/claude-code/issues/92953) | [Feature Request] Implement agent spawn validation to reduce unnecessary token usage |
| openai/codex | [#43855](https://github.com/openai/codex/issues/43855) | Codex stops after compaction |
| anthropics/anthropic-sdk-python | [#1922](https://github.com/anthropics/anthropic-sdk-python/pull/1922) | fix(streaming): wrap mid-stream transport errors as APITimeoutError/APIConnectionError |
| mistralai/mistral-vibe | [#1065](https://github.com/mistralai/mistral-vibe/pull/1065) | fix(app_server): increase connector tool limit to 1000 (#1056) |
| mixelpixx/Konnect | [#481](https://github.com/mixelpixx/Konnect/pull/481) | fix(drc): name what owns each DRC report item |
| google/adk-python | [#7044](https://github.com/google/adk-python/pull/7044) | fix(plugins): wrap class descriptors from __dict__ |
| anthropics/anthropic-sdk-python | [#1921](https://github.com/anthropics/anthropic-sdk-python/pull/1921) | fix(streaming): raise the exception class matching an in-stream error's type |
| anthropics/claude-agent-sdk-python | [#1250](https://github.com/anthropics/claude-agent-sdk-python/pull/1250) | fix: forward strict tool-use flag through tools/list for SDK MCP servers |
| UKGovernmentBEIS/inspect_ai | [#5266](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5266) | fix(scorer): normalize symbol assumptions before math() equivalence |
| openai/openai-agents-python | [#4890](https://github.com/openai/openai-agents-python/pull/4890) | fix: keep the file when apply_patch does a case-only rename |
| xai-org/xai-sdk-python | [#207](https://github.com/xai-org/xai-sdk-python/pull/207) | fix: use monotonic clock in PollTimer to survive wall-clock jumps |
| monk-io/monk-plugin | [#496](https://github.com/monk-io/monk-plugin/pull/496) | fix(windows): write mcp_config.json as UTF-8 without BOM on Windows PowerShell 5.1 (#367) |
| UKGovernmentBEIS/inspect_ai | [#5261](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5261) | Fix math() scoring a symbolic answer differently depending on target notation |
| anthropics/anthropic-sdk-python | [#1914](https://github.com/anthropics/anthropic-sdk-python/pull/1914) | fix(memory): require a separator after the /memories prefix |
| google/adk-python | [#7012](https://github.com/google/adk-python/pull/7012) | fix(tools): check_require_confirmation fails closed on non-bool callable return |
| cohere-ai/cohere-python | [#807](https://github.com/cohere-ai/cohere-python/pull/807) | [HTTPXodus] migrate httpx to httpx2 (hard switch; closes #806) |
| browser-use/browser-use | [#5663](https://github.com/browser-use/browser-use/pull/5663) | fix(llm): keep every system message in the Anthropic request |
| NousResearch/hermes-agent | [#102089](https://github.com/NousResearch/hermes-agent/pull/102089) | fix(copilot-acp): stop completion.model impersonating a model that never ran |
| anthropics/claude-agent-sdk-python | [#1246](https://github.com/anthropics/claude-agent-sdk-python/pull/1246) | Fix raw asyncio cancellation leaking CLI subprocesses |
| anthropics/anthropic-sdk-python | [#1906](https://github.com/anthropics/anthropic-sdk-python/pull/1906) | test(memory): cover alias, symlink and rename cases for the root guards |
| google/adk-python | [#6957](https://github.com/google/adk-python/pull/6957) | fix(auth): stop OAuth2 client_secret and tokens from leaking over /run, /run_sse, /run_live |
| google/adk-python | [#6942](https://github.com/google/adk-python/pull/6942) | fix(sessions): normalize session id on read and delete too |
| truera/trulens | [#2730](https://github.com/truera/trulens/pull/2730) | fix(database): SQL-level aggregation in pre-OTel leaderboard |
| xai-org/xai-sdk-python | [#204](https://github.com/xai-org/xai-sdk-python/pull/204) | fix: account polling elapsed time on the monotonic clock |
| huggingface/smolagents | [#2678](https://github.com/huggingface/smolagents/pull/2678) | fix(types): fix AgentImage numpy/tensor conversion and color inversion bug |
| BerriAI/litellm | [#37789](https://github.com/BerriAI/litellm/pull/37789) | fix(compact): count the team model rate limit descriptor once |
| huggingface/smolagents | [#2665](https://github.com/huggingface/smolagents/pull/2665) | Fix color inversion for tensor-backed `AgentImage` |
| agno-agi/agno | [#9633](https://github.com/agno-agi/agno/pull/9633) | fix: stringify non-string enum values in Gemini convert_schema |
| NousResearch/hermes-agent | [#88378](https://github.com/NousResearch/hermes-agent/pull/88378) | fix(update): purge stale modules before dashboard cleanup on the ZIP path |
| mem0ai/mem0 | [#6935](https://github.com/mem0ai/mem0/pull/6935) | fix(milvus): convert COSINE distance to similarity in _parse_output |
| anthropics/anthropic-sdk-python | [#1815](https://github.com/anthropics/anthropic-sdk-python/pull/1815) | fix(streaming): initialize usage when message_start omits it |
| dipakkrishnan/windup | [#7](https://github.com/dipakkrishnan/windup/pull/7) | Clean up plist and runner on failed launchctl bootstrap |
| mem0ai/mem0 | [#6859](https://github.com/mem0ai/mem0/pull/6859) | fix(vector_stores/azure_ai_search): raise on failed indexing results |
| anthropics/claude-cookbooks | [#803](https://github.com/anthropics/claude-cookbooks/pull/803) | fix(managed-agents): bind approval to exact merge |
| browserbase/stagehand | [#2527](https://github.com/browserbase/stagehand/pull/2527) | fix(locator): serialize click input events |
| modelcontextprotocol/python-sdk | [#3221](https://github.com/modelcontextprotocol/python-sdk/pull/3221) | fix(server): reject concurrent duplicate JSON-RPC request ids |
| paperclipai/paperclip | [#10412](https://github.com/paperclipai/paperclip/pull/10412) | fix(heartbeat): make agent wakeup idempotency keys actually deduplicate |
| openai/openai-agents-python | [#3998](https://github.com/openai/openai-agents-python/pull/3998) | fix: defer session save until after output guardrails |
| anthropics/claude-agent-sdk-python | [#1148](https://github.com/anthropics/claude-agent-sdk-python/pull/1148) | Default strict_mcp_config to true |
| anthropics/claude-code | [#81672](https://github.com/anthropics/claude-code/pull/81672) | fix(hookify): make package import independent of the install directory name |
| openai/openai-agents-python | [#3984](https://github.com/openai/openai-agents-python/pull/3984) | fix(memory): prevent close() race and enforce closed state in AsyncSQLiteSession |
| anthropics/claude-agent-sdk-python | [#1112](https://github.com/anthropics/claude-agent-sdk-python/pull/1112) | fix(transport): unblock read_messages when the CLI dies but orphans hold its stdout pipe |
| anthropics/claude-agent-sdk-python | [#1109](https://github.com/anthropics/claude-agent-sdk-python/pull/1109) | fix: surface prompt stream errors instead of hanging query() forever |
| anthropics/skills | [#1423](https://github.com/anthropics/skills/pull/1423) | feat: add delivery-verification — session-end quality gate |
| NousResearch/hermes-agent | [#48229](https://github.com/NousResearch/hermes-agent/pull/48229) | fix: escape launchd plist values |
| louislva/claude-peers-mcp | [#58](https://github.com/louislva/claude-peers-mcp/pull/58) | Detect orphaned MCP server and exit cleanly |

---

Generated by `github_evidence_snapshot.py` on 2026-12-22T23:44:05Z. Regenerated weekly; the dated full archive lives outside GitHub. Email addresses and a few identifiers in quoted text are redacted in this copy; every quote links to its unredacted original.

---

<!--ecosystem-map:start-->

## 🧩 One piece of a working system

This repository is one piece lifted out of a live operation: one engineer running a fleet of
machines, built with Claude as implementation collaborator; the machines reach consensus with
each other and wake the human only for money or the irreversible. It was extracted after it
survived production, not written as a demo — and it runs on its own: nothing here phones home
to the rest.

**See how the whole thing fits together → [SYSTEM.md](https://github.com/tonydzi/tonydzi/blob/main/SYSTEM.md)**

<!--ecosystem-map:end-->

## AI contributors

This project is built by a human + AI team, and the git log says so: Claude writes most of
the code, Codex and Grok review it, Gemini feeds the research. Each is credited on a commit
**only if its output changed that commit's content** — no decorative credits. Lab-wide
policy, one source for every repo: [AI-CONTRIBUTORS.md](https://github.com/tonydzi/.github/blob/main/AI-CONTRIBUTORS.md).
