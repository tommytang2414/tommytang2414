[![Tommy Tang — Enterprise security, AI and automation](./tommy-tang.png)](https://tommytang-portfolio.vercel.app/?lang=en&lens=master&case=enterprise-grc-suite#stage)

I build security systems that help teams decide which vendors need attention, what evidence an auditor can rely on and when a vulnerability is safe to close.

[Enterprise case studies](https://tommytang-portfolio.vercel.app/?lang=en&lens=master&case=enterprise-grc-suite#stage) · [繁中企業案例](https://tommytang-portfolio.vercel.app/?lang=zh&lens=master&case=enterprise-grc-suite#stage) · [Business automation](https://tommytang-portfolio.vercel.app/?lang=en&lens=sme#stage) · [Discuss a project](https://tommytang-portfolio.vercel.app/?lang=en&lens=sme#contact)

## Enterprise security in production

At a regulated fintech company, I designed and operated 10 security and compliance systems.

**[Third-party risk](https://tommytang-portfolio.vercel.app/?lang=en&lens=master&case=enterprise-grc-suite#stage) · 200+ vendors**

I automated questionnaire delivery and evidence collection. AI prepared an initial risk assessment with links to the source material. Reviewers made the final call.

**[Audit evidence](https://tommytang-portfolio.vercel.app/?lang=en&lens=master&case=enterprise-grc-suite#stage) · 800+ controls**

I connected the compliance platform, internal wiki and issue tracker so reviewers could trace each control back to its supporting records. Audit preparation went from about three months to one week.

**[Enterprise MCP gateway](https://tommytang-portfolio.vercel.app/?lang=en&lens=master&case=enterprise-mcp-gateway#stage) · 160+ tools**

I built a Model Context Protocol (MCP) gateway to connect AI assistants to internal systems. Each request was tied to a user, and the gateway removed secrets from audit logs.

## Independent security engineering

I built these tools to answer two questions at different points in a software release. The demos use synthetic data.

| Decision | What the tool checks |
| --- | --- |
| [**Can we ship?**](https://tommytang-portfolio.vercel.app/?lang=en&lens=master&case=devops-scanner#stage) | **DevOps Scanner** combines dependency checks with access tests across three user roles. In a pilot, the first build had four critical access control findings. The corrected build passed all 15 tests. |
| [**Can we close the finding?**](https://tommytang-portfolio.vercel.app/?lang=en&lens=master&case=avm#stage) | **AI Vulnerability Manager** checks that the dependency lockfile matches the release and requires fresh verification after deployment before closing a finding. |

## Open source

- [**Tines MCP Server**](https://github.com/tommytang2414/tines-mcp-server) connects AI assistants to security workflows, actions and execution history.
- [**Watchtower**](https://github.com/tommytang2414/watchtower) monitors websites and scheduled jobs and routes alerts to operators.
- [**AI Management Office**](https://github.com/tommytang2414/ai-management-office) tracks who owns a task, who reviewed the latest revision and who approved it.
- [**Pre-AI Decision Gate**](https://github.com/tommytang2414/pre-ai-decision-gate) filters routine monitoring checks and keeps exceptions visible until review.
- [**n8n MCP Server**](https://github.com/tommytang2414/n8n-mcp-server) connects AI assistants to n8n workflows.
- [**PDF Toolkit**](https://github.com/tommytang2414/pdf-toolkit) merges, splits and rotates documents in the browser. [Try the app](https://pdf-toolkit-hazel.vercel.app/)
