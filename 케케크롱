<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>청소년 민원 플랫폼</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f5f7fa; color: #333; line-height: 1.6; }
        .container { max-width: 1200px; margin: 0 auto; display: flex; flex-direction: column; min-height: 100vh; }
        .header { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 40px 20px; text-align: center; }
        .header h1 { font-size: 2.5rem; margin-bottom: 10px; }
        .header p { font-size: 1.1rem; opacity: 0.9; }
        .navbar { display: flex; gap: 10px; padding: 20px; background-color: white; justify-content: center; flex-wrap: wrap; }
        .nav-btn { padding: 10px 20px; border: 2px solid #667eea; background: white; color: #667eea; border-radius: 5px; cursor: pointer; font-weight: 600; transition: all 0.3s; }
        .nav-btn:hover, .nav-btn.active { background-color: #667eea; color: white; }
        .main-content { flex: 1; padding: 40px 20px; }
        .section { display: none; }
        .section.active { display: block; }
        .section-header { text-align: center; margin-bottom: 30px; }
        .section-header h2 { font-size: 2rem; margin-bottom: 10px; }
        .welcome-box { background: white; padding: 40px; border-radius: 10px; text-align: center; max-width: 800px; margin: 0 auto; }
        .welcome-box h2 { color: #667eea; margin-bottom: 15px; }
        .info-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; margin: 30px 0; }
        .info-card { background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%); padding: 20px; border-radius: 8px; border-left: 4px solid #667eea; }
        .info-card h3 { color: #667eea; margin-bottom: 10px; }
        .btn { padding: 12px 24px; border: none; border-radius: 5px; cursor: pointer; font-weight: 600; transition: all 0.3s; }
        .btn-primary { background-color: #667eea; color: white; }
        .btn-primary:hover { background-color: #5568d3; }
        .btn-agree { background-color: #10b981; color: white; }
        .btn-disagree { background-color: #ef4444; color: white; }
        .form { background: white; padding: 30px; border-radius: 10px; max-width: 700px; margin: 0 auto; }
        .form-group { margin-bottom: 25px; }
        .form-group label { display: block; margin-bottom: 8px; font-weight: 600; }
        .form-group input, .form-group select, .form-group textarea { width: 100%; padding: 12px; border: 2px solid #e5e7eb; border-radius: 5px; font-size: 1rem; font-family: inherit; }
        .form-group textarea { resize: vertical; min-height: 120px; }
        .filter-box { display: flex; gap: 15px; margin-bottom: 30px; flex-wrap: wrap; }
        .filter-box select { padding: 10px 15px; border: 2px solid #e5e7eb; border-radius: 5px; }
        .complaint-list { display: grid; gap: 20px; }
        .complaint-card { background: white; padding: 20px; border-radius: 8px; border-left: 4px solid #667eea; cursor: pointer; transition: all 0.3s; }
        .complaint-card:hover { transform: translateY(-5px); }
        .complaint-header { display: flex; justify-content: space-between; align-items: start; margin-bottom: 12px; flex-wrap: wrap; gap: 10px; }
        .complaint-title { font-size: 1.2rem; font-weight: 600; margin: 0; flex: 1; }
        .complaint-category { padding: 5px 12px; background-color: #667eea; color: white; border-radius: 20px; font-size: 0.8rem; font-weight: 600; }
        .complaint-meta { font-size: 0.9rem; color: #666; margin-bottom: 12px; }
        .complaint-content { color: #555; margin-bottom: 15px; }
        .complaint-stats { display: flex; gap: 30px; padding-top: 15px; border-top: 1px solid #e5e7eb; flex-wrap: wrap; }
        .stat { display: flex; gap: 8px; }
        .stat-number { font-weight: 700; font-size: 1.1rem; }
        .stat-agree { color: #10b981; }
        .stat-disagree { color: #ef4444; }
        .stat-total { color: #667eea; }
        .empty-message { text-align: center; padding: 60px 20px; color: #999; }
        .modal { display: none; position: fixed; z-index: 1000; left: 0; top: 0; width: 100%; height: 100%; background-color: rgba(0, 0, 0, 0.5); }
        .modal.active { display: flex; align-items: center; justify-content: center; }
        .modal-content { background-color: white; padding: 30px; border-radius: 10px; max-width: 600px; width: 90%; position: relative; }
        .close { position: absolute; right: 20px; top: 20px; font-size: 28px; cursor: pointer; }
        .modal-title { font-size: 1.5rem; margin-bottom: 10px; }
        .vote-section { margin-top: 30px; padding-top: 20px; border-top: 2px solid #e5e7eb; }
        .vote-buttons { display: flex; gap: 15px; margin-bottom: 20px; }
        .vote-buttons .btn { flex: 1; text-align: center; }
        .progress-bar { width: 100%; height: 25px; background-color: #e5e7eb; border-radius: 5px; overflow: hidden; margin-bottom: 15px; }
        .progress-fill { height: 100%; display: flex; align-items: center; justify-content: center; color: white; font-weight: 600; }
        .progress-fill.agree { background-color: #10b981; }
        .progress-fill.disagree { background-color: #ef4444; }
        .stats-container { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 25px; }
        .stat-card { background: white; padding: 25px; border-radius: 10px; border-top: 4px solid #667eea; }
        .stat-card h3 { margin-bottom: 20px; }
        .stat-item { display: flex; justify-content: space-between; padding: 12px 0; border-bottom: 1px solid #f0f0f0; }
        .stat-item-value { font-weight: 700; color: #667eea; }
        .footer { background-color: #333; color: white; text-align: center; padding: 20px; margin-top: 40px; }
        @media (max-width: 768px) { .navbar { flex-direction: column; } .nav-btn { width: 100%; } .vote-buttons { flex-direction: column; } }
    </style>
</head>
<body>
    <div class="container">
        <header class="header">
            <h1>🏛️ 청소년 민원 플랫폼</h1>
            <p>청소년의 목소리를 모으는 민주적 참여 공간</p>
        </header>

        <nav class="navbar">
            <button class="nav-btn active" onclick="showSection('home', event)">홈</button>
            <button class="nav-btn" onclick="showSection('register', event)">민원 등록</button>
            <button class="nav-btn" onclick="showSection('list', event)">민원 목록</button>
            <button class="nav-btn" onclick="showSection('statistics', event)">통계</button>
        </nav>

        <main class="main-content">
            <section id="home" class="section active">
                <div class="welcome-box">
                    <h2>청소년의 목소리가 중요합니다</h2>
                    <p>학교, 지역사회, 정책에 대한 여러분의 생각을 나누세요.<br>찬성과 반대 투표를 통해 청소년들의 진정한 의견을 파악합니다.</p>
                    <div class="info-cards">
                        <div class="info-card">
                            <h3>📝 민원 등록</h3>
                            <p>학교 및 사회 문제에 대한 개선 사항을 제안하세요</p>
                        </div>
                        <div class="info-card">
                            <h3>🗳️ 투표</h3>
                            <p>다른 청소년들의 민원에 찬성/반대 투표하세요</p>
                        </div>
                        <div class="info-card">
                            <h3>📊 결과 확인</h3>
                            <p>청소년들의 의견 결과를 실시간으로 확인하세요</p>
                        </div>
                    </div>
                    <button class="btn btn-primary" onclick="showSection('register', event)" style="padding: 15px 40px; font-size: 1.1rem;">첫 민원 등록하기</button>
                </div>
            </section>

            <section id="register" class="section">
                <div class="section-header">
                    <h2>민원 등록</h2>
                    <p>청소년들이 느끼는 문제점과 개선안을 자유롭게 작성해주세요</p>
                </div>
                <form id="complaintForm" class="form">
                    <div class="form-group">
                        <label for="category">카테고리 *</label>
                        <select id="category" required>
                            <option value="">선택해주세요</option>
                            <option value="교육">교육 정책</option>
                            <option value="학교">학교 생활</option>
                            <option value="안전">안전 및 보안</option>
                            <option value="환경">환경</option>
                            <option value="교통">교통</option>
                            <option value="문화">문화 및 여가</option>
                            <option value="복지">청소년 복지</option>
                            <option value="기타">기타</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="title">민원 제목 *</label>
                        <input type="text" id="title" placeholder="민원의 제목을 작성해주세요" required>
                        <small id="titleCount">0/100자</small>
                    </div>
                    <div class="form-group">
                        <label for="content">민원 내용 *</label>
                        <textarea id="content" placeholder="문제점과 개선안을 상세히 작성해주세요" required></textarea>
                        <small id="contentCount">0/500자</small>
                    </div>
                    <div class="form-group">
                        <label for="nickname">닉네임 *</label>
                        <input type="text" id="nickname" placeholder="닉네임을 입력해주세요" required>
                    </div>
                    <div class="form-group">
                        <label><input type="checkbox" id="agree" required> 개인정보 수집 및 이용에 동의합니다</label>
                    </div>
                    <button type="submit" class="btn btn-primary">민원 등록하기</button>
                </form>
            </section>

            <section id="list" class="section">
                <div class="section-header">
                    <h2>민원 목록</h2>
                    <p>등록된 민원들을 확인하고 투표에 참여하세요</p>
                </div>
                <div class="filter-box">
                    <select id="filterCategory" onchange="filterComplaints()">
                        <option value="">모든 카테고리</option>
                        <option value="교육">교육 정책</option>
                        <option value="학교">학교 생활</option>
                        <option value="안전">안전 및 보안</option>
                        <option value="환경">환경</option>
                        <option value="교통">교통</option>
                        <option value="문화">문화 및 여가</option>
                        <option value="복지">청소년 복지</option>
                        <option value="기타">기타</option>
                    </select>
                    <select id="sortBy" onchange="sortComplaints()">
                        <option value="recent">최신순</option>
                        <option value="popular">인기순</option>
                        <option value="agree">찬성 많음</option>
                    </select>
                </div>
                <div id="complaintList" class="complaint-list"></div>
            </section>

            <section id="statistics" class="section">
                <div class="section-header">
                    <h2>투표 통계</h2>
                    <p>청소년들의 의견을 데이터로 확인하세요</p>
                </div>
                <div id="statsContainer" class="stats-container"></div>
            </section>
        </main>

        <div id="complaintModal" class="modal">
            <div class="modal-content">
                <span class="close" onclick="closeModal()">&times;</span>
                <div id="modalBody"></div>
            </div>
        </div>

        <footer class="footer">
            <p>&copy; 2026 청소년 민원 플랫폼 | 청소년의 민주적 참여를 위하여</p>
        </footer>
    </div>

    <script>
        // 데이터 관리 클래스
        class ComplaintManager {
            constructor() {
                this.complaints = JSON.parse(localStorage.getItem('complaints')) || [];
                this.votes = JSON.parse(localStorage.getItem('votes')) || {};
                this.initSampleData();
            }

            initSampleData() {
                if (this.complaints.length === 0) {
                    this.complaints = [
                        { id: 1, category: '교육', title: '학교 급식의 질 개선', content: '현재 학교 급식의 질이 많이 떨어지고 있습니다. 신선한 식재료를 사용하고, 영양가 있는 메뉴 개발이 필요합니다.', nickname: '행복한학생', createdAt: '2026-06-15 14:30', agree: 23, disagree: 5 },
                        { id: 2, category: '학교', title: '학교 휴식 시간 연장', content: '수업 시간이 너무 길어서 학생들의 집중력이 떨어집니다. 휴식 시간을 10분 더 늘려주세요.', nickname: '피곤한청소년', createdAt: '2026-06-14 10:15', agree: 45, disagree: 8 },
                        { id: 3, category: '환경', title: '학교 주변 환경 정화', content: '학교 주변이 쓰레기로 가득 차 있습니다. 정기적인 환경 정화 운동이 필요합니다.', nickname: '환경사랑', createdAt: '2026-06-13 16:45', agree: 67, disagree: 3 },
                        { id: 4, category: '안전', title: '등하교 보안카메라 설치', content: '등하교 길에 보안 카메라가 부족합니다. 어두운 골목길에 CCTV를 설치해주세요.', nickname: '안전제일', createdAt: '2026-06-12 09:00', agree: 34, disagree: 2 },
                        { id: 5, category: '문화', title: '청소년 문화 공간 확충', content: '청소년들이 자유롭게 모일 수 있는 문화 공간이 부족합니다. 청소년 센터 확충이 필요합니다.', nickname: '문화애호가', createdAt: '2026-06-11 13:20', agree: 56, disagree: 7 }
                    ];
                    this.saveComplaints();
                    this.complaints.forEach(c => {
                        this.votes[c.id] = { agree: c.agree, disagree: c.disagree, voted: false };
                    });
                    this.saveVotes();
                }
            }

            saveComplaints() { localStorage.setItem('complaints', JSON.stringify(this.complaints)); }
            saveVotes() { localStorage.setItem('votes', JSON.stringify(this.votes)); }

            addComplaint(complaint) {
                const newComplaint = {
                    id: Date.now(),
                    ...complaint,
                    createdAt: new Date().toLocaleString('ko-KR'),
                    agree: 0,
                    disagree: 0
                };
                this.complaints.unshift(newComplaint);
                this.saveComplaints();
                this.votes[newComplaint.id] = { agree: 0, disagree: 0, voted: false };
                this.saveVotes();
                return newComplaint;
            }

            getComplaintById(id) { return this.complaints.find(c => c.id === id); }

            addVote(complaintId, voteType) {
                if (!this.votes[complaintId]) this.votes[complaintId] = { agree: 0, disagree: 0, voted: false };
                if (voteType === 'agree') this.votes[complaintId].agree++;
                else if (voteType === 'disagree') this.votes[complaintId].disagree++;
                this.votes[complaintId].voted = true;
                this.saveVotes();
                const complaint = this.getComplaintById(complaintId);
                if (complaint) {
                    complaint.agree = this.votes[complaintId].agree;
                    complaint.disagree = this.votes[complaintId].disagree;
                    this.saveComplaints();
                }
            }

            getVoteStats(complaintId) { return this.votes[complaintId] || { agree: 0, disagree: 0, voted: false }; }
        }

        const manager = new ComplaintManager();
        let filteredComplaints = [...manager.complaints];

        function showSection(sectionId, event) {
            if (event) event.preventDefault();
            document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
            document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
            document.getElementById(sectionId).classList.add('active');
            event.target.classList.add('active');
            if (sectionId === 'list') displayComplaints();
            if (sectionId === 'statistics') displayStatistics();
        }

        document.getElementById('complaintForm').addEventListener('submit', e => {
            e.preventDefault();
            const complaint = {
                category: document.getElementById('category').value,
                title: document.getElementById('title').value,
                content: document.getElementById('content').value,
                nickname: document.getElementById('nickname').value
            };
            manager.addComplaint(complaint);
            document.getElementById('complaintForm').reset();
            document.getElementById('titleCount').textContent = '0/100자';
            document.getElementById('contentCount').textContent = '0/500자';
            alert('민원이 성공적으로 등록되었습니다! 🎉');
            filteredComplaints = [...manager.complaints];
            displayComplaints();
            displayStatistics();
        });

        document.getElementById('title').addEventListener('input', function() {
            this.value = this.value.substring(0, 100);
            document.getElementById('titleCount').textContent = `${this.value.length}/100자`;
        });

        document.getElementById('content').addEventListener('input', function() {
            this.value = this.value.substring(0, 500);
            document.getElementById('contentCount').textContent = `${this.value.length}/500자`;
        });

        function displayComplaints() {
            filteredComplaints = [...manager.complaints];
            const categoryFilter = document.getElementById('filterCategory').value;
            if (categoryFilter) filteredComplaints = filteredComplaints.filter(c => c.category === categoryFilter);
            sortComplaints();
            const listContainer = document.getElementById('complaintList');
            if (filteredComplaints.length === 0) {
                listContainer.innerHTML = '<p class="empty-message">등록된 민원이 없습니다!</p>';
                return;
            }
            listContainer.innerHTML = filteredComplaints.map(complaint => `
                <div class="complaint-card" onclick="openComplaintModal(${complaint.id})">
                    <div class="complaint-header">
                        <h3 class="complaint-title">${complaint.title}</h3>
                        <span class="complaint-category">${complaint.category}</span>
                    </div>
                    <div class="complaint-meta">👤 ${complaint.nickname} | 📅 ${complaint.createdAt}</div>
                    <p class="complaint-content">${complaint.content.substring(0, 80)}...</p>
                    <div class="complaint-stats">
                        <div class="stat"><span class="stat-number stat-agree">${complaint.agree}</span> 찬성</div>
                        <div class="stat"><span class="stat-number stat-disagree">${complaint.disagree}</span> 반대</div>
                        <div class="stat"><span class="stat-number stat-total">${complaint.agree + complaint.disagree}</span> 총투표</div>
                    </div>
                </div>
            `).join('');
        }

        function filterComplaints() { displayComplaints(); }

        function sortComplaints() {
            const sortBy = document.getElementById('sortBy').value;
            if (sortBy === 'recent') filteredComplaints.sort((a, b) => b.id - a.id);
            else if (sortBy === 'popular') filteredComplaints.sort((a, b) => (b.agree + b.disagree) - (a.agree + a.disagree));
            else if (sortBy === 'agree') filteredComplaints.sort((a, b) => b.agree - a.agree);
        }

        function openComplaintModal(complaintId) {
            const complaint = manager.getComplaintById(complaintId);
            const stats = manager.getVoteStats(complaintId);
            const totalVotes = stats.agree + stats.disagree || 1;
            const agreePercent = Math.round((stats.agree / totalVotes) * 100);
            const disagreePercent = Math.round((stats.disagree / totalVotes) * 100);

            document.getElementById('modalBody').innerHTML = `
                <h2 class="modal-title">${complaint.title}</h2>
                <div style="font-size: 0.9rem; color: #666; margin-bottom: 20px;">🏷️ ${complaint.category} | 👤 ${complaint.nickname} | 📅 ${complaint.createdAt}</div>
                <h3 style="margin: 20px 0 10px;">민원 내용</h3>
                <div style="background-color: #f9f9f9; padding: 15px; border-radius: 5px; margin-bottom: 20px;">${complaint.content}</div>
                <div class="vote-section">
                    <h3>🗳️ 투표하기</h3>
                    <div class="vote-buttons">
                        <button class="btn btn-agree" onclick="vote(${complaintId}, 'agree')">👍 찬성</button>
                        <button class="btn btn-disagree" onclick="vote(${complaintId}, 'disagree')">👎 반대</button>
                    </div>
                    <h4>투표 결과</h4>
                    <div style="margin-bottom: 15px;">
                        <div style="display: flex; justify-content: space-between; font-weight: 600; margin-bottom: 5px;">
                            <span>찬성</span> <span>${stats.agree}표 (${agreePercent}%)</span>
                        </div>
                        <div class="progress-bar"><div class="progress-fill agree" style="width: ${agreePercent}%;"></div></div>
                    </div>
                    <div>
                        <div style="display: flex; justify-content: space-between; font-weight: 600; margin-bottom: 5px;">
                            <span>반대</span> <span>${stats.disagree}표 (${disagreePercent}%)</span>
                        </div>
                        <div class="progress-bar"><div class="progress-fill disagree" style="width: ${disagreePercent}%;"></div></div>
                    </div>
                    <p style="text-align: center; margin-top: 15px; color: #999; font-size: 0.9rem;">총 투표: ${totalVotes}명</p>
                </div>
            `;
            document.getElementById('complaintModal').classList.add('active');
        }

        function vote(complaintId, voteType) {
            manager.addVote(complaintId, voteType);
            openComplaintModal(complaintId);
            displayComplaints();
            displayStatistics();
            alert(voteType === 'agree' ? '✅ 찬성 투표했습니다!' : '❌ 반대 투표했습니다!');
        }

        function closeModal() { document.getElementById('complaintModal').classList.remove('active'); }

        window.onclick = e => {
            const modal = document.getElementById('complaintModal');
            if (e.target === modal) modal.classList.remove('active');
        }

        function displayStatistics() {
            const statsContainer = document.getElementById('statsContainer');
            if (manager.complaints.length === 0) {
                statsContainer.innerHTML = '<p class="empty-message">데이터가 없습니다.</p>';
                return;
            }

            const categoryStats = {};
            manager.complaints.forEach(c => {
                if (!categoryStats[c.category]) categoryStats[c.category] = { total: 0 };
                categoryStats[c.category].total++;
            });

            const topComplaints = [...manager.complaints].sort((a, b) => (b.agree + b.disagree) - (a.agree + a.disagree)).slice(0, 5);

            statsContainer.innerHTML = `
                <div class="stat-card">
                    <h3>📊 전체 통계</h3>
                    <div class="stat-item"><span>등록된 민원</span> <span class="stat-item-value">${manager.complaints.length}개</span></div>
                    <div class="stat-item"><span>총 투표</span> <span class="stat-item-value">${manager.complaints.reduce((s, c) => s + c.agree + c.disagree, 0)}표</span></div>
                    <div class="stat-item"><span>찬성</span> <span class="stat-item-value" style="color: #10b981;">${manager.complaints.reduce((s, c) => s + c.agree, 0)}표</span></div>
                    <div class="stat-item"><span>반대</span> <span class="stat-item-value" style="color: #ef4444;">${manager.complaints.reduce((s, c) => s + c.disagree, 0)}표</span></div>
                </div>
                <div class="stat-card">
                    <h3>🏆 카테고리별</h3>
                    ${Object.entries(categoryStats).map(([cat, stats]) => `<div class="stat-item"><span>${cat}</span> <span class="stat-item-value">${stats.total}건</span></div>`).join('')}
                </div>
                <div class="stat-card">
                    <h3>⭐ 인기 민원</h3>
                    ${topComplaints.map(c => `<div class="stat-item"><span>${c.title.substring(0, 15)}...</span> <span class="stat-item-value">${c.agree + c.disagree}표</span></div>`).join('')}
                </div>
            `;
        }

        displayComplaints();
        displayStatistics();
    </script>
</body>
</html>
